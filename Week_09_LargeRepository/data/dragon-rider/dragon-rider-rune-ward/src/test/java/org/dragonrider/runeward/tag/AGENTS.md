# org/dragonrider/runeward/tag

Tests for the namespace tag and the autowire post-processor.

## Files
- `DRAGONRIDERBeanPostProcessorTest.java`: plain JUnit. Null bean returns null; loads `springctx-dragonridergonridertags-1/2/3.xml` via `ClassPathXmlApplicationContext` and expects a `dragonrider` bean; `ContextLocation.valueOf("NONE")`.
- `package-info.java`: package docs.

## Gotchas
- The test refers to `springctx-dragonridergonridertags-N.xml`, but the resource files are named `springctx-dragonridertags-N.xml` (double rename artefact). These tests probably fail to find the files; I did not run them.
