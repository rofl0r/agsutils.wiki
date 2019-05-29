private notes about possible bugfixes

#### sisters secret

```diff
--- globalscript.s
+++ globalscript.s.patched
@@ -298,7 +298,7 @@
        sourceline 44
        thisaddr 625
        sourceline 45
-       li ax, 0
+       li ax, 1
        li mar, glUnlock
        memwrite4 ax
        sourceline 46
```

#### gemini rue

```diff
--- globalscript.s
+++ globalscript.s.patched
@@ -4618,7 +4618,7 @@
        sourceline 301
        thisaddr 0
        sourceline 305
-       li ax, 1
+       li ax, 0
        li mar, demoVersion
        memwrite4 ax
        sourceline 312
```

additionally, a hexeditor needs to be used to change `aMusic33` and `aMusic34` to `aMusic17` each (each one has one occurence), as the referenced files are missing.