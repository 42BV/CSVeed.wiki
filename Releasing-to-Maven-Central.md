1. Update the version in the POM

2. Commit & push

3. Push out a tag

```
    git tag -a v0.x.0 -m "Version 0.x.0 Stable"
    git push --tags
```

4. Deploy to Sonatype

```
    mvn clean deploy -P sonatype-oss-release
```

5. Log in to Sonatype (https://oss.sonatype.org), find the repository and "Close" it

6. "Release" the repository
