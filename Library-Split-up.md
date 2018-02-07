## Description
Separation of non-AL_UsdMaya dependant code. 

| Package | Library  | Folder Hierarchy | Namespaces | Major Dependencies
| ------------- | ------------- | ------------- | ------------- |  ------------- | 
| AL_Utils | AL_Utils.so  | utils/AL/event  | AL::event |  | 
| AL_MayaUtils | AL_MayaUtils.so  | mayautils/AL/maya/utils  | AL::maya:utils |  Maya
| AL_MayaUtils | AL_MayaUtils.so  | mayautils/AL/maya/event  | AL::maya::event | Maya
| AL_USDUtils | AL_USDUtils.so  | usdutils/AL/usd/utils  | AL::usd::utils | USD
| AL_USDMayaUtils | AL_USDMayaUtils.so  | usdmaya/AL/usdmaya/utils  | AL::usdmaya::utils | USD, Maya

### How it works Internally:
- Our AL_USDMaya package has dependencies on these Utils packages
- Now, building AL_USDMaya only builds AL_USDMaya(not the other AL_*Utils packages)
- all_tests in AL_USDMaya only runs AL_USDMaya's tests
- AL_MayaUtils now has it's own tests and can be triggered with all_tests

### How it works externally
- Building AL_USDMaya also builds all the Utils libraries
- all_tests runs AL_USDMaya's and AL_MayaUtils.so tests