# FullWorkflow PDF protection generation

The contract source is `full-workflow-pdf-protection.json`. Its legacy graph was
verified from the DataContract members, required flags and enum wire values of
SigniFlow.Connect 2026.6.1.1. That package records source commit
`971b6bbe52d8479791c7dcf11a2d3e73715583f8`; this change starts from that commit.
The previously bundled `openapi.yaml` describes a ceremony endpoint and cannot
regenerate FullWorkflow. It is left unchanged.

The added legacy JSON wire members are `PdfPasswordProtectionField`,
`PdfProtectionStateField` and `WarningsField`, following the existing Serializable
VB contract's backing-field convention. The optional configuration contains
`Password` and `Hint`. Omitting it keeps older caller behavior. A present object
with a blank password permits creation with `PDF_USER_PASSWORD_MISSING`.

Regenerate only the affected models with the pinned OpenAPI Generator 7.8.0 and
Java 11 or newer:

```powershell
java -jar openapi-generator-cli-7.8.0.jar generate `
  -g csharp --library httpclient `
  -i api/full-workflow-pdf-protection.json `
  -c api/pdf-protection-generator.json `
  -t templates/csharp `
  --global-property "models=FullWorkflowRequestPdfProtection:FullWorkflowResponsePdfProtection:PdfPasswordProtectionOptions:PdfProtectionAppliedState:PdfProtectionWarning,modelDocs=false,modelTests=false,apis=false,supportingFiles=false" `
  -o .
```

The templates start from upstream 7.8.0 C#. `modelGeneric.mustache` redacts
properties with OpenAPI `format: password` in `ToString`.
`model.mustache` omits an unused alias absent from the existing SDK and generates
additive partial classes for schemas marked `x-pdf-partial-class`. The original
FullWorkflow model files, constructors, nullable enums, decimal values and equality
members remain unchanged. The extension wire members omit null values.
Serialization for transmission remains intact. Callers must still redact the
configuration in log projections rather than mutating a live request.

Build/pack with `dotnet build src/SigniFlow.Connect/SigniFlow.Connect.csproj` and
`dotnet pack src/SigniFlow.Connect/SigniFlow.Connect.csproj -o <local-output>`.
The development package is pinned by the OpenAPI consumer. Publishing that package
and deploying either application require separate delivery authorization.
