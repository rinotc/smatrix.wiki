## 使い方

at `build.sbt`

```scala
resolvers += "GitHub Package Registry" at "https://maven.pkg.github.com/rinotc/smatrix"
credentials += Credentials(
  "GitHub Package Registry",
  "maven.pkg.github.com",
  "rinotc",
  sys.env.getOrElse("GITHUB_TOKEN", "N/A") // Personal Access Token は read:packages 権限が必要
)

libraryDependencies += "smatrix" %% "smatrix" % "<version>",
```
