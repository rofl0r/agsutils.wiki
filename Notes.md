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