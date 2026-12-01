# src/license

Inputs for the Maven license plugin (referenced by `license.licenseResolver` in the module pom).

- `header.ftl`: FreeMarker template for file headers. Content is only `${file.name} (${projectName}) by Cedrick LUNVEN`.
- `licenses.properties`: empty file.

Do not put code here. Java files carry an `#%L ... #L%` Apache-2.0 header block that the plugin manages.
