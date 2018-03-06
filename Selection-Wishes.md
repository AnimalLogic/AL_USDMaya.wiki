# Integrating Hydra selection with VP2 selection.

Currently we have two Maya API mechanisms to provide your own selection:

1. **MPxSurfaceShapeUI::select**: works in VP1, or in VP2 with MAYA_VP2_USE_VP1_SELECTION enabled. 
2. **MPxDrawOverride::userSelect**: This interface is too limited to be useful sadly :(

Given that the MPxDrawOverride::userSelect API doesn't really work for us, the rest of this discussion will focus around the MPxSurfaceShapeUI api. I'm not advocated a preference for one or the other _(i.e. If the new API is added to the MPxDrawOverride, that would be fine with me!)_

For some background context. We have a single proxy shape node, which represents an entire scene (character, environment, camera, and light caches). So when selecting into the proxy shape it's worth considering that we may be selecting multiple objects that don't physically exist within Maya. Hopefully with UFE we'll be able to keep it that way, and things should become a little simpler!

A vastly oversimplified explanation of the current selection approach looks something like:

1. **step1:** Grab some context from Maya. e.g. world/perspective matrices, render settings (culling mode, wireframe/shaded, etc). 
2. **step2:** We then call into UsdImaging to perform the actual hit testing. (shown below).
3. **step3:** We then have to report back to Maya the selected objects, and their respective hit depths. **This is where all of the problems start :(**


```c++
// from the point of view of this discussion, this function is irrelevant :)
SdfPath ignore_me(const SdfPath& a, const SdfPath& b, const int c);

// step 1:
// So having been given the MSelectInfo class by Maya, 
// We'll gather some useful params from it (just some
// matrices, and some viewport settings for culling etc).
void gatherSomeContextFromMSelectInfo(
  const MSelectInfo& selectInfo,  //< given to us from maya
  GfMatrix4d& viewMatrix, //< output
  GfMatrix4d& projectionMatrix, //< output
  GfMatrix4d& worldToLocalSpace, //< output
  UsdImagingGLEngine::RenderParams& displayParams); //< output

// step 2: Query UsdImaging for the objects that were selected (and their depths)
bool doUsdImagingHitTesting(
  UsdImagingGLEngine* hydraEngine,
  GfMatrix4d viewMatrix, 
  GfMatrix4d projectionMatrix, 
  GfMatrix4d worldToLocalSpace, 
  SdfPathVector rootPaths,
  UsdImagingGLEngine::RenderParams displayParams,
  UsdImagingGLEngine::HitBatch& hitBatch)
{
  return hydraEngine->TestIntersectionBatch(
          viewMatrix, //< self explanatory
          projectionMatrix, //< self explanatory
          worldToLocalSpace, //< self explanatory
          rootPaths, //< allows us to enable/disable sections of the scene (e.g. scenery)
          displayParams,  //< settings for backface culling, wireframe, etc
          5, //< a pick resolution (not relevant for discussion)
          ignore_me, //< not relevant for this discussion!
          &hitBatch); //< the returned selection results.
}

// step 3: Covered in detail later on
void passSelectedObjectsToMaya(
  MSelectInfo& selectInfo,
  const UsdImagingGLEngine::HitBatch& hitBatch,
  MSelectionList& selectionList, 
  MPointArray& worldSpaceSelectPoints);


// Pseudo-Code of how the proxy shape selection *should* look
bool ProxyShapeUI::select(
   MSelectInfo& selectInfo, 
   MSelectionList& selectionList, 
   MPointArray& worldSpaceSelectPoints) const
{
  GfMatrix4d viewMatrix, projectionMatrix, worldToLocalSpace;
  UsdImagingGLEngine::RenderParams displayParams;

  // step 1: grab some context from maya
  gatherSomeContextFromMSelectInfo(
    selectInfo, 
    viewMatrix,
    projectionMatrix,
    worldToLocalSpace,
    displayParams);

  UsdImagingGLEngine* hydraEngine = getEngineFromSomewhere();
  SdfPathVector rootPaths;
  rootPaths.push_back("/");

  // step 2: get selection info from UsdImaging
  UsdImagingGLEngine::HitBatch hitBatch;
  if(doUsdImagingHitTesting(
        hydraEngine,
        viewMatrix, 
        projectionMatrix, 
        worldToLocalSpace, 
        rootPaths,
        displayParams,
        hitBatch))
  {
    // step 3: let Maya know what has been selected.
    passSelectedObjectsToMaya(selectInfo, hitBatch, selectionList, worldSpaceSelectPoints);
    return true;
  }

  return false;
}
```

## passSelectedObjectsToMaya: What We Want! :)

If I had an API that allowed me to do the following, my life would be trivially simple!

```c++
void passSelectedObjectsToMaya(
  MSelectInfo& selectInfo,
  const UsdImagingGLEngine::HitBatch& hitBatch,
  MSelectionList& selectionList, 
  MPointArray& worldSpaceSelectPoints)
{
  for(auto it = hitBatch.begin(), e = hitBatch.end(); it != e; ++it)
  {
    const UsdImagingGLEngine::HitInfo& hit = it->second;

    // grab the USD path and the world space hit location
    SdfPath usdPrimPath = hit.GetPrimPath();
    MPoint worldSpaceHitLocation = hit.GetPoint();

    // combine the MDagPath of the proxy shape, with the USD Path,
    // and form some magic UFE path to the UsdPrim
    MUFEDagPath ufePath = convertUsdPathToUFE(
        usdPrimPath, 
        selectInfo.selectPath());

    // and now, I just want Maya to do the depth testing, and combine the result
    // into the currently active UFE selection list (taking into account the 
    // XOR/add/replace/remove selection modes automatically). 
    selectInfo.add(
      ufePath, 
      worldSpaceHitLocation,
      selectionList,
      worldSpaceSelectPoints);
  }
}
```

It would also be useful to get an additional virtual on MPxSurfaceShapeUI (or MPxDrawOverride) that would provide me some context of what has happened **AFTER** Maya's entire selection routine has been run. e.g.

```c++
class MyProxyShapeUI : public MPxSurfaceShapeUI
{
  // See the array of paths below? It's quite important for me! :)
  // When I render the USD Stage in UsdImaging, i need to provide it 
  // a set of paths to render as selected objects 
  // (e.g. green wireframe highlighting)
  //
  // With the current selection API, this is a nightmare to maintain. 
  // I can't modify this array within select() itself, since even though
  // I know one of my objects may have been selected, it is entirely 
  // possible that a Maya mesh (e.g. polycube) is actually in front 
  // of my shape, and so my selection is invalid. 
  // 
  SdfPathArray m_selectedPaths;

  // What I really need, is Maya to let me know *AFTER* selection has 
  // happened, that some changes to the selection of UFE nodes has 
  // occurred as a result of the click. 
  virtual void postUFESelect(
    const MUFEDagPathArray& selected,
    const MUFEDagPathArray& deselected) override
  {
    // so now I can always keep my m_selectedPaths up to date!
    removeFromSelectedPaths(m_selectedPaths, deselected);
    addToSelectedPaths(m_selectedPaths, selected);
  }
};

```

## Additional API: The ability to set/query selection in C++, MEL, and Python

One final point really, would be the ability to query the selection _(at a minimum in C++)_, and python/MEL for the TD's would be a nice to have _(If it's only in C++ initially, we can easily bind that to python/MEL ourselves)_

```c++
// The ability to add/replace/remove/clear/toggle UFE selections 
ufeSelect -r "|proxyShape1/scene_root/environment/table";

// The ability to list selected UFE paths
ls -ufesl 

// The same, but starting from some root node
ls -ufesl -root "|proxyShape1"

// be able to list selected UFE paths by applying some form of type filter?
// I don't know how this would work? Problably would require some form 
// of MPxUFESelectionFilter to be provided from our plugin?
// A "nice to have" eventually, but can probably live without it in the short term!
ls -ufesl -ufetype "UsdGeomMesh"
```



