To share data in order to demonstrate the power of Pandora, we would ask you to prepare your corpus as such.

### Name

The github repository should be called `HipsterPhilology/pandora-data-NAME` in camelCase for `Name`


### Directory structure

The directory structure should follow the following : 

```
+ data\
+    + train\
+    + test\
+    + dev\
+ models\
+    + pytorch\
+    + keras\
+ config.txt
+ README.md 
+ LICENSE
+ PandoraVersion
```

### Descriptions of file and folders

#### data/*

This folder contains all data needed to compile your project. This chould include dev and test data.

#### models/*

This folder contains the compiled model of Pandora. One directory per backend used. You are not forced to provide both models for each sample

#### config.txt

The configuration you use to run Pandora from this directory

#### README.md

Explanation about the corpus, its sources, fund that were used. Anything you might feel relevant. License information can be written here as a duplication of `LICENSE`

#### LICENSE

Declaration of the License

#### PandoraVersion

Simple plaintext file that contains only the git hash of the pandora version used to compile models