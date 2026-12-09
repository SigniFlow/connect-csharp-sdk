# SigniFlow.Connect.Model.FullWorkflowRequestWorkflowUsersListField

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActionField** | **ActionField** |  | 
**AllowProxyField** | **ProxyAllowedField** |  | 
**AutoSignField** | **bool** | ### Enable auto sign.  &#x60;True &#x3D; Signature will be applied automaticly False &#x3D; User will need to login and Sign&#x60;  | 
**EnforcePersonalCertificateField** | **bool?** | Set to `true` to require a personal digital certificate. | [optional]
**PersonalCertificateTypeField** | **string** | Selects the signer’s certificate type and enables enforcement. | [optional]
**EmailAddressField** | **string** | Workflow user&#39;s email addresses. | [optional] 
**GroupStepField** | [**FullWorkflowRequestGroupStepField**](FullWorkflowRequestGroupStepField.md) |  | [optional] 
**LanguageCodeField** | **string** | #### Sets the display language for the user ##### ISO 2 Digit Code  &#x60;en &#x3D; English es &#x3D; Spanish fr &#x3D; French&#x60;  | [optional] 
**LatitudeField** | **string** | The current GPS lattitude location where the signing is taking place from. Needs to be paired with the longitude field. | 
**LongitudeField** | **string** | The current GPS longitudelocation where the signing is taking place from. Needs to be paired with the lattitude field. | 
**MobileNumberField** | **string** | Group user&#39;s mobile number. | [optional] 
**PreloadedFaceToFaceSignersField** | **List&lt;Object&gt;** | Preloaded user&#39;s who will be using the face to face signature field. | [optional] 
**SignReasonField** | **string** | Reason for signature. | [optional] 
**SignerPasswordField** | **string** | Face to face user&#39;s password. | [optional] 
**UserFirstNameField** | **string** | Face to face user&#39;s first name. | [optional] 
**UserFullNameField** | **string** | Face to face user&#39;s full name. | [optional] 
**UserLastNameField** | **string** | Face to face user&#39;s last name. | [optional] 
**WorkflowUserFieldsField** | [**List&lt;FullWorkflowRequestWorkflowUserFieldsField&gt;**](FullWorkflowRequestWorkflowUserFieldsField.md) | The list of the workflowed documents field. | 

Use these fields on the signer inside `FullWorkflowRequest.WorkflowUsersListField`. Leaving both properties unset omits them from the JSON request.

Supported values for `PersonalCertificateTypeField` are `All`, `UsbKeyCertificate`, `LawTrustCertificate`, `DigiCertCertificate`, `DigiCertSwitzerland`, and `SigniFlowDefaultCertificate`. When the business requires personal certificates, each signer must explicitly enable enforcement or select an eligible type. `All` and `SigniFlowDefaultCertificate` permit the default signing route and are rejected under that policy.

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

