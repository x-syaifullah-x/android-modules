# Module Started Android Library

```bash
gradlew :module_name:publishToMavenLocal
```

<!-- space -->
<!-- &nbsp; -->

```gradle
repositories {
    mavenLocal()
}

dependencies {
    implementation "id.xxx.module:module_name:$rootProject.ext.vModule"
}
```

- ## needed for security challenge
  ### [firebase-auth-recaptcha](https://github.com/x-syaifullah-x/firebase-auth-recaptcha)

---