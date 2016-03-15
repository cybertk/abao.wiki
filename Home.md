#Welcome to the **abao** wiki!

##News
* [2016-03-12] New pre-release (1.4b5) now available!
* [2016-02-26] New pre-release (1.4b4) now available!
* [2016-02-19] New pre-release (1.4b3) now available!

##SIGNIFICANT USER-VISIBLE CHANGE
With **beta5** release, a `--server` argument replaced the old required command-line parameter.
Assuming your web service (a.k.a., endpoint) is running at `http://localhost:8080`:

If using current version (**beta5**) and RAML-specified `baseUri` property matches endpoint:
```bash
$ RAML="webservice.raml"
$ abao ${RAML}
```

If using current version (**beta5**), but *without* matching RAML-specified `baseUri` property:
```bash
$ RAML="webservice.raml"
$ ENDPOINT="http://localhost:8080"
$ abao ${RAML} --server ${ENDPOINT}
```

If using an *older* version of **abao**:
```bash
$ RAML="webservice.raml"
$ ENDPOINT="http://localhost:8080"
$ abao ${RAML} ${ENDPOINT}
```

##Next Up...
* Generate skeleton hooks file from RAML (#77)

##Notes
If your RAML references external JSON schema files, the `--schemas` argument will be needed to preload them.