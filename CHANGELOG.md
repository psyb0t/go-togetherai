# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.12.0, 2026-12-30

- Breaking: the upstream spec added the `include_deleted` query parameter to the list files operation. `Client.GetV1Files`, `ClientWithResponses.GetV1FilesWithResponse` and `NewGetV1FilesRequest` now take a `*GetV1FilesParams` argument, so callers must pass it (use `nil` for none). `ClientInterface` and `ClientWithResponsesInterface` changed the same way.
- Added `GetV1FilesParams` with the `IncludeDeleted` field.
- Added `DeletedAt`, `DeletionReason` and `LastUsedAt` to `FileResponse`, with the `FileResponseDeletionReason` type and its `FileResponseDeletionReasonRetention` and `FileResponseDeletionReasonUser` values.
- Added `JSON410` and `GetJSON410` to `GetV1FilesIdContentResponse`.
- Added `ResumeFromCheckpointRef` to `RLStartTrainingSessionRequest` and `RLTrainingSession`. It starts a session from a LoRA adapter in the model registry and excludes `ResumeFromCheckpointId`.
- Updated the doc comments for `RLSampleBody.CaptureStabilityInfo` and `RLSampledSequence.Logprobs`. With stability capture enabled, log probabilities use the sampling temperature.

## v0.11.2, 2026-12-22

- Updated the generated doc comments for `GetBillingUsage` and `GetBillingUsageWithResponse` on `ClientInterface`, `Client`, `ClientWithResponsesInterface` and `ClientWithResponses`. The summary is now "Get project billing usage", and the description points to `GET /v1/org/billing/usage` for organization-wide usage.

## v0.11.1, 2026-12-18

- Added the Score Centering loss: `RLLossTypeLOSSTYPESCORECENTERING` and the `ScoreCenteringParams` field on `RLLossConfig`.
- Added `RLScoreCenteringLossParams` with `ImportanceWeighting`, `KlCoeff`, `KlEstimator`, `MisHigh`, `MisLow` and `TisClip` fields.
- Added the `RLScoreCenteringImportanceWeighting` enum (`MIS`, `NONE`, `TIS`, `UNSPECIFIED`) and the `RLScoreCenteringKLEstimator` enum (`K1`, `K3`, `UNSPECIFIED`), each with a `Valid` method.
- Added the `CaptureStabilityInfo` field to `RLSampleBody` and the `CaptureKey` field to `RLSampledSequence`.
- Added the `RLStabilityInfoSegment` type and the `StabilityInfoSegments` field on `RLTrainingSample`.

## v0.11.0, 2026-12-16

- Added the capacity check operation: `Client.CapacityServiceCheckCapacity`, `ClientWithResponses.CapacityServiceCheckCapacityWithResponse`, `NewCapacityServiceCheckCapacityRequest`, `ParseCapacityServiceCheckCapacityResponse`, `CapacityServiceCheckCapacityParams` and `CapacityServiceCheckCapacityResponse`.
- Added the `GPUClusterCapacity` type, which reports GPU, capacity pool, preemptible and shared storage availability.
- Added the `OrderBy` query parameter to `ListTrainingSessionsParams`, with the `ListTrainingSessionsParamsOrderBy` type and its `created_at` and `updated_at` values, plain, `asc` and `desc`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained `CapacityServiceCheckCapacity` and `CapacityServiceCheckCapacityWithResponse`, so custom implementations or mocks must add them.

## v0.10.0, 2026-12-11

- Breaking: the upstream spec split the billing usage line item into a fixed and a usage variant. `BillingUsageLineItem` is now a discriminated union, so its `AppliedCredit`, `Attributes`, `Cost`, `PricingDimensions`, `ProductName`, `Quantity` and `UnitPrice` fields were removed. Read them through `AsFixedBillingLineItem` or `AsUsageBillingLineItem`.
- Removed `BillingUsageLineItemAppliedCreditType` and its `CREDIT`, `POSTPAID` and `PREPAID` constants. Use `FixedBillingLineItemAppliedCreditType` or `UsageBillingLineItemAppliedCreditType` instead.
- Added `FixedBillingLineItem` and `UsageBillingLineItem`, with the `FixedBillingLineItemType` and `UsageBillingLineItemType` enums. `BillingUsageLineItem` gained `Discriminator`, `ValueByDiscriminator`, `MarshalJSON`, `UnmarshalJSON` and the `From...` and `Merge...` helpers.
- Added the `GetOrganizationBillingUsage` operation: `Client.GetOrganizationBillingUsage`, `ClientWithResponses.GetOrganizationBillingUsageWithResponse`, `NewGetOrganizationBillingUsageRequest`, `ParseGetOrganizationBillingUsageResponse`, `GetOrganizationBillingUsageParams` with its `day` and `hour` granularity values, and `GetOrganizationBillingUsageResponse`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained the new billing usage methods, so custom implementations or mocks must add them.
- Breaking: removed `JSON504` and `GetJSON504` from `WhoamiResponse2`.
- Bumped the Go toolchain to 1.26.12 in `go.mod` and `Dockerfile.dev`, which fixes three `net/http` standard library vulnerabilities (GO-2026-7049, GO-2026-7051 and GO-2026-7052).

## v0.9.0, 2026-12-04

- Breaking: the upstream spec dropped the `canopylabs/orpheus-3b-0.1-ft` text-to-speech model, so `AudioSpeechRequestModel0Canopylabsorpheus3b01Ft` was removed.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained the new `Responses` methods, so custom implementations or mocks must add them.
- Added the Responses operation: `Client.Responses`, `Client.ResponsesWithBody`, `ClientWithResponses.ResponsesWithResponse` and `ClientWithResponses.ResponsesWithBodyWithResponse`, plus `NewResponsesRequest`, `NewResponsesRequestWithBody`, `ParseResponsesResponse` and the `ResponsesCreateRequest` type with its tool, tool call and input types.
- Added the `IpAllowlist` field to `DECreateEndpointRequest`, `DEEndpoint` and `DEEndpointUpdate`, with the new `DEIPAllowlist` type.
- Added the `Channels` field to `DEModelConfig` and the `Channel` query parameter to `ConfigServiceListProjectConfigsParams`.
- Added `JSON503` to `GetBillingUsageResponse`, and `JSON402`, `JSON403` and `JSON503` to `PostV1FilesUploadResponse`.
- Updated generated doc comments across `client.gen.go`.

## v0.8.0, 2026-11-24

- Breaking: the upstream spec renamed the evaluation operations and marked them deprecated. Removed `Client.CreateEvaluationJob`, `Client.CreateEvaluationJobWithBody`, `Client.GetAllEvaluationJobs`, `Client.GetEvaluationJobDetails`, `Client.GetEvaluationJobStatusAndResults` and `Client.GetModelList`, with the matching `ClientWithResponses` methods, `New...Request` builders, `Parse...Response` functions, response types, `GetAllEvaluationJobsParams`, `GetModelListParams` and `CreateEvaluationJobJSONRequestBody`.
- Added the replacements: `Client.PostV1Evaluation`, `Client.PostV1EvaluationWithBody`, `Client.GetV1Evaluation`, `Client.GetV1EvaluationId`, `Client.GetV1EvaluationIdStatus` and `Client.GetV1EvaluationModelList`, with `ClientWithResponses` methods, request builders, parsers, `PostV1EvaluationJSONRequestBody`, `GetV1EvaluationParams` and `GetV1EvaluationModelListParams`. The status enum is now `GetV1EvaluationIdStatus200JSONResponseBodyStatus`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` dropped the old evaluation methods and gained the new ones, so custom implementations or mocks must change.
- The `Evaluation*` model types are now marked deprecated and their field comments were removed.
- Added `ModelName` and `TrafficWeight` to `CreateDeploymentRequest`, `UpdateDeploymentRequest` and `DeploymentResponseItem`.
- Added `ServingState` and the `DEAdapterEntryServingState` enum to `DEAdapterEntry`.
- Added `UnitPrices` to `DESupportedModel`, with `DESupportedModelUnitPrice`, `DESupportedModelUnitPriceTier` and `DESupportedModelUnitPriceUnit`.
- Added `EstimatedDoneAt` to `VideoJob`.

## v0.7.1, 2026-11-16

- Added the optional `PlacementGroup` (`*string`) and `Regions` (`*[]string`) fields to `CreateDeploymentRequest`, `UpdateDeploymentRequest`, `DeploymentResponseItem` and `RevisionDetailResponse`.
- `PlacementGroup` co-locates deployments that share a value onto one cluster. `Regions` limits a deployment to clusters in the listed regions, as exact names or prefix families such as "us-east".
- On `UpdateDeploymentRequest`, an empty string clears `PlacementGroup` and an empty array clears `Regions`. Omitting a field leaves it unchanged.

## v0.7.0, 2026-11-13

- Breaking: the upstream spec replaced the `GB200_SXM` GPU type with `GB200_NVL`. Removed `GPUClusterCreateRequestCommonGpuTypeGB200SXM`, `GPUClusterCreateRequestLegacyNvidiaGpuTypeGB200SXM`, `GPUClusterCreateRequestNvidiaVersionGpuTypeGB200SXM` and `GPUClusterInfoGpuTypeGB200SXM`. Added `GPUClusterCreateRequestCommonGpuTypeGB200NVL`, `GPUClusterCreateRequestLegacyNvidiaGpuTypeGB200NVL`, `GPUClusterCreateRequestNvidiaVersionGpuTypeGB200NVL` and `GPUClusterInfoGpuTypeGB200NVL`.
- Added the `EstimateRollout` operation: `Client.EstimateRollout`, `Client.EstimateRolloutWithBody`, `ClientWithResponses.EstimateRolloutWithResponse` and `ClientWithResponses.EstimateRolloutWithBodyWithResponse`, plus `NewEstimateRolloutRequest`, `NewEstimateRolloutRequestWithBody`, `ParseEstimateRolloutResponse`, `EstimateRolloutJSONRequestBody`, `EstimateRolloutResponse`, `RLEstimateRolloutRequest` and `RLEstimateRolloutResponse`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained the four new `EstimateRollout` methods, so custom implementations or mocks must add them.
- Added `MaxSurge` and `MaxUnavailable` to `DECreateRolloutRequest` and `DERollout`, and the `DERolloutConditionCategoryROLLOUTFAILURECATEGORYSURGEBUDGET` constant.
- Added `NumTrainerReplicas` to `RLComputeConfig` and `RLComputeConfigCreateRequest`.
- The module now requires Go 1.26.11 instead of 1.26.10. The development image and the setup reference in the agent skill use the same version.

## v0.6.0, 2026-11-10

- Added the `VolumeServiceGetOrganizationModel` operation: `Client.VolumeServiceGetOrganizationModel`, `ClientWithResponses.VolumeServiceGetOrganizationModelWithResponse`, `NewVolumeServiceGetOrganizationModelRequest`, `ParseVolumeServiceGetOrganizationModelResponse` and `VolumeServiceGetOrganizationModelResponse`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained `VolumeServiceGetOrganizationModel` and `VolumeServiceGetOrganizationModelWithResponse`, so custom implementations or mocks must add the methods.
- Added `OrderBy` to `VolumeServiceListModelsParams` and `VolumeServiceListOrganizationModelsParams`. It is sent as the `orderBy` query parameter.
- Added `CreatedAt` and `UpdatedAt` to `DEModel`.

## v0.5.0, 2026-11-05

- Development image package installation uses HTTPS and bounded retries for signed snapshot indexes and package downloads.
- Breaking: Together AI specification 2.0.0 no longer generates TorchpassConfig and TorchpassState. Remove references to these models when updating.

## v0.4.0, 2026-10-28

- Breaking: the type of `GPUClusterInfo.GpuType` changed from `interface{}` to the new `GPUClusterInfoGpuType`. Code that reads or sets the field as an untyped value must use the new type.
- Added the `GPUClusterInfoGpuType` enum with the constants `GPUClusterInfoGpuTypeB200SXM`, `GPUClusterInfoGpuTypeB300SXM`, `GPUClusterInfoGpuTypeGB200SXM`, `GPUClusterInfoGpuTypeH100SXM`, `GPUClusterInfoGpuTypeH100SXMINF`, `GPUClusterInfoGpuTypeH200SXM`, `GPUClusterInfoGpuTypeL40PCIE` and `GPUClusterInfoGpuTypeRTX6000PCI`, and a `Valid` method.
- Added the `GB200_SXM` GPU type: `GPUClusterCreateRequestCommonGpuTypeGB200SXM`, `GPUClusterCreateRequestLegacyNvidiaGpuTypeGB200SXM` and `GPUClusterCreateRequestNvidiaVersionGpuTypeGB200SXM`.
- Added the `ExtendModelResourcesExpiry` operation: `Client.ExtendModelResourcesExpiry`, `Client.ExtendModelResourcesExpiryWithBody`, `ClientWithResponses.ExtendModelResourcesExpiryWithResponse` and `ClientWithResponses.ExtendModelResourcesExpiryWithBodyWithResponse`, plus `NewExtendModelResourcesExpiryRequest`, `NewExtendModelResourcesExpiryRequestWithBody`, `ParseExtendModelResourcesExpiryResponse`, `ExtendModelResourcesExpiryJSONRequestBody`, `ExtendModelResourcesExpiryResponse` and `RLExtendModelResourcesExpiryRequest`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gained the four new `ExtendModelResourcesExpiry` methods, so custom implementations or mocks of them must add the methods.
- Added `InactiveTimeout` to `RLCreateModelResourcesRequest` and `RLModelResources`, and `ExpiresAt` to `RLModelResources`.
- Added `TtlSeconds` to `CreateSecretRequest` and `UpdateSecretRequest`, `TtlSeconds` and `ExpiresAt` to `SecretResponseItem`, and `ValueFromSecretExpiresAt` to `EnvironmentVariable`.

## v0.3.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.3.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.3.1, 2026-10-23

- Added the optional `AppliedCredit` field to `BillingUsageLineItem`. It holds the credit that covers the usage and is nil for uncovered usage.
- Added the `BillingUsageLineItemAppliedCreditType` type with the constants `BillingUsageLineItemAppliedCreditTypeCREDIT`, `BillingUsageLineItemAppliedCreditTypePOSTPAID` and `BillingUsageLineItemAppliedCreditTypePREPAID`, and a `Valid` method.

## v0.3.0, 2026-10-22

- Breaking: the upstream spec dropped the optional `remediation_id` query parameter from the create remediation operation, so `RemediationServiceCreateRemediationParams` was removed.
- Breaking: the `params *RemediationServiceCreateRemediationParams` argument was removed from `Client.RemediationServiceCreateRemediation`, `Client.RemediationServiceCreateRemediationWithBody`, `ClientWithResponses.RemediationServiceCreateRemediationWithResponse` and `ClientWithResponses.RemediationServiceCreateRemediationWithBodyWithResponse`. The `ClientInterface` and `ClientWithResponsesInterface` entries changed the same way.
- Breaking: `NewRemediationServiceCreateRemediationRequest` and `NewRemediationServiceCreateRemediationRequestWithBody` no longer take the params argument.

## v0.2.0, 2026-10-21

- Breaking: the generated client now follows the new upstream spec, which puts the version in each path. Create the client with the base URL `https://api.together.ai` and drop `/v1` or `/v2`. One client now reaches both versions.
- Breaking: methods without a version in their name were removed and replaced by versioned ones. For example `Client.GetFineTunesModelsSupported`, `Client.GetFiles`, `Client.GetBatches` and `Client.GetDeployments` became `GetV1FineTunesModelsSupported`, `GetV1Files`, `GetV1Batches` and `GetV1Deployments`. The `WithResponse` variants and the `ClientInterface` and `ClientWithResponsesInterface` entries changed the same way, as did the matching params types such as `GetFineTunesModelsLimitsParams`.
- Breaking: the upstream spec dropped `GET /v1/models`, so `Client.Models`, `ClientWithResponses.ModelsWithResponse` and `ModelsParams` are gone. `SupportedModelsServiceListSupportedModelsWithResponse` calls `/v2/supported-models` and returns a different shape, with the models in `JSON200.Data`.
- Breaking: `ChatCompletionMessageParam.FromChatCompletionFunctionMessageParam` and `MergeChatCompletionFunctionMessageParam` were removed.
- Breaking: the `FunctionCall` field was removed from the delta in `ChatCompletionChunk.Choices`.
- Added many `V1` operations, for example `GetV1FilesIdContent`, `PostV1FineTunesEstimatePrice`, `PostV1ImagesGenerations` and `PostV1DeploymentsIdRollback`. See the type definitions for the full list.
- The module now requires Go 1.26.10, which fixes `GO-2026-6809` in `crypto/x509`. The development image is pinned to the same version.
- The README, the agent skill and the tests use the new base URL and the supported models call.

## v0.1.3, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The setup reference says that operations under `/organizations`, `/public`, `/supported-models`, `/videos` and some `/projects` paths use the `https://api.together.ai/v2` server, which the generated client does not switch to on its own, so they need a second client with that base URL.

## v0.1.2, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.1, 2026-10-16

- Added the `go-togetherai` agent skill. It installs with `claude plugin install go-togetherai@psyb0t` in Claude Code, `codex plugin add go-togetherai@psyb0t` in Codex and `openclaw skills install @psyb0t/go-togetherai` from ClawHub.

## v0.1.0, 2026-10-16

- Added `together`, a REST client generated with oapi-codegen from Together AI's OpenAPI document (spec version 2.0.0, OpenAPI 3.1.0).
- `make generate` downloads the current spec from docs.together.ai, patches the two shapes oapi-codegen can't read (discriminators without a mapping, inline enums on array items inside a union) and regenerates the client. The spec is not committed.
