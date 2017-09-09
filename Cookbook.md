# Migration

## Handling Missing Inst Vars

**Use Case Scenario**: You are migrating FileReferences from Pharo 4 to Pharo 6.1. This will fail because FileSystem has a #workingDirectory instVar in the source image, but not in the target.

**Solution** ([from Pharo Users ML](http://forum.world.st/STON-Skip-Inst-Var-tp4967139p4967168.html)):
Implement FileSystem class>>#stonAllInstVarNames to skip workingDirectory, or implement/customize FileSystem>>#stonOn: and/or #fromSton: