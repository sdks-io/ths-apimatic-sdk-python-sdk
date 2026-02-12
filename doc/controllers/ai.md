# AI

```python
ai_controller = client.ai
```

## Class Name

`AiController`

## Methods

* [Create Agent Conversation](../../doc/controllers/ai.md#create-agent-conversation)
* [Create Conversation](../../doc/controllers/ai.md#create-conversation)
* [Get Data Source Suggestions](../../doc/controllers/ai.md#get-data-source-suggestions)
* [Get NL Instructions](../../doc/controllers/ai.md#get-nl-instructions)
* [Get Relevant Questions](../../doc/controllers/ai.md#get-relevant-questions)
* [Query Get Decomposed Query](../../doc/controllers/ai.md#query-get-decomposed-query)
* [Send Agent Message](../../doc/controllers/ai.md#send-agent-message)
* [Send Agent Message Streaming](../../doc/controllers/ai.md#send-agent-message-streaming)
* [Send Message](../../doc/controllers/ai.md#send-message)
* [Set NL Instructions](../../doc/controllers/ai.md#set-nl-instructions)
* [Single Answer](../../doc/controllers/ai.md#single-answer)


# Create Agent Conversation

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.13.0.cl or later</span>

#### Endpoint URL

```python
def create_agent_conversation(self,
                             body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateAgentConversationRequest`](../../doc/models/create-agent-conversation-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AgentConversation`](../../doc/models/agent-conversation.md).

## Example Usage

```python
body = CreateAgentConversationRequest(
    metadata_context=ContextPayloadV2Input(),
    conversation_settings=ConversationSettingsInput(
        enable_contextual_change_analysis=False,
        enable_natural_language_answer_generation=True,
        enable_reasoning=False
    )
)

result = ai_controller.create_agent_conversation(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Create Conversation

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.4.0.cl or later</span>

Creates a Conversation object to start an AI-driven conversation based on a specific data model.

Requires at least view access to the metadata object specified in the request.

#### Usage guidelines

This API requires the `metadata_identifier` parameter to define the context for the conversation.

You can also specify the tokens to initiate the conversation as shown in this example:

`"tokens": "[tea],[sales],[type]"`

If the API request is successful, ThoughtSpot returns the ID of the conversation.

> ###### Note:
> 
> * This endpoint is currently in Beta. Breaking changes may be introduced before the endpoint is made Generally Available.
> * This endpoint requires Spotter - please contact ThoughtSpot support to enable Spotter on your cluster.

#### Endpoint URL

```python
def create_conversation(self,
                       body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateConversationRequest`](../../doc/models/create-conversation-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Conversation`](../../doc/models/conversation.md).

## Example Usage

```python
body = CreateConversationRequest(
    metadata_identifier='metadata_identifier2'
)

result = ai_controller.create_conversation(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Data Source Suggestions

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.15.0.cl or later</span>

Provides relevant data source recommendations for a user-submitted natural language query.

To use this API, the user must have at least view-level access to the underlying metadata entities referenced in the response.

#### Usage guidelines

The request must include a `query` string via the request body.

The returned results include metadata such as:

- `confidence`: a float indicating the model's confidence in the relevance of each recommendation
- `details`: includes `data_source_identifier`, `data_source_name`, and `description` of each recommended data source
- `reasoning`: rationale provided by the LLM to explain why each data source was recommended

If the API request is successful, ThoughtSpot returns a ranked list of data sources, each annotated with relevant reasoning.

> ###### Note:
> 
> * This endpoint is currently in Beta. Breaking changes may be introduced before it is made Generally Available.
> * This endpoint requires Spotter — please contact ThoughtSpot Support to enable Spotter on your cluster.

#### Endpoint URL

```python
def get_data_source_suggestions(self,
                               body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GetDataSourceSuggestionsRequest`](../../doc/models/get-data-source-suggestions-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`EurekaDataSourceSuggestionResponse`](../../doc/models/eureka-data-source-suggestion-response.md).

## Example Usage

```python
body = GetDataSourceSuggestionsRequest(
    query='query6'
)

result = ai_controller.get_data_source_suggestions(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get NL Instructions

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.15.0.cl or later</span>

This API allows users to retrieve existing natural language (NL) instructions for a specific data-model. These instructions guide the AI system in understanding data context and generating more accurate responses when processing natural language queries.

#### Usage guidelines

To retrieve NL instructions for a data-model, the request must include:

- `data_source_identifier`: The unique ID of the data-model to retrieve NL instructions

The API returns a response object with:

- `nl_instructions_info`: An array of instruction objects, each containing:
  - `instructions`: Array of text instructions for natural language processing
  - `scope`: The scope of the instruction (`GLOBAL`). It can be extended to data-model-user scope in future.

#### Instructions Scope

- **GLOBAL**: Instructions that apply globally across the system on the given data-model (currently only global instructions are supported)

> ###### Note:
> 
> * To use this API, the user needs atleast view access on the data-model and they must use corresponding org related bearerToken where the data-model exists.
> * This endpoint is currently in Beta. Breaking changes may be introduced before the endpoint is made Generally Available.
> * Available from version 10.15.0.cl and later.
> * This endpoint requires Spotter — please contact ThoughtSpot Support to enable Spotter on your cluster.
> * Use this API to view currently configured instructions before modifying them with `setNLInstructions`.

#### Endpoint URL

```python
def get_nl_instructions(self,
                       body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GetNlInstructionsRequest`](../../doc/models/get-nl-instructions-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`EurekaGetNlInstructionsResponse`](../../doc/models/eureka-get-nl-instructions-response.md).

## Example Usage

```python
body = GetNlInstructionsRequest(
    data_source_identifier='data_source_identifier2'
)

result = ai_controller.get_nl_instructions(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Relevant Questions

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.13.0.cl or later</span>

Breaks down a user-submitted query into a series of analytical sub-questions using relevant contextual metadata.

To use this API, the user must have at least view-level access to the referenced metadata objects.

#### Usage guidelines

To accurately generate relevant questions, the request must include at least one of the following metadata identifiers within `metadata_context` : `conversation_identifier`, `answer_identifiers`, `liveboard_identifiers`, or `data_source_identifiers`.

You can further enhance the quality and precision of breakdown by providing additional `ai_context` such as:

- `content`: User provided content like text data, csv data as a string message to provide context & potentially improve the quality of the response.
- `instructions`: User specific text instructions sent to AI system for processing the query.

Additional optional parameters include:

- `limit_relevant_questions`: Controls the maximum number of relevant questions returned. Defaults to 5 if not specified.
- `bypass_cache`: If set to true, forces fresh computation instead of returning cached results.

If the API request is successful, ThoughtSpot returns a list of relevant analytical queries, each aligned with the user's original question. Each returned question includes the query string, along with the identifier and name of the corresponding data source.

> ###### Note:
> 
> * This endpoint is currently in Beta. Breaking changes may be introduced before the endpoint is made Generally Available.
> * This endpoint requires Spotter - please contact ThoughtSpot support to enable Spotter on your cluster.

#### Endpoint URL

```python
def get_relevant_questions(self,
                          body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GetRelevantQuestionsRequest`](../../doc/models/get-relevant-questions-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`EurekaGetRelevantQuestionsResponse`](../../doc/models/eureka-get-relevant-questions-response.md).

## Example Usage

```python
body = GetRelevantQuestionsRequest(
    metadata_context=MetadataContext(),
    query='query6'
)

result = ai_controller.get_relevant_questions(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Query Get Decomposed Query

**This endpoint is deprecated.**

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.7.0.cl or later</span>

#### Endpoint URL

```python
def query_get_decomposed_query(self,
                              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`QueryGetDecomposedQueryRequest`](../../doc/models/query-get-decomposed-query-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`EurekaDecomposeQueryResponse`](../../doc/models/eureka-decompose-query-response.md).

## Example Usage

```python
body = QueryGetDecomposedQueryRequest()

result = ai_controller.query_get_decomposed_query(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Send Agent Message

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.15.0.cl or later</span>

This API allows users to initiate or continue an agent (Spotter) conversation by submitting one or more natural language messages.
To use this API, the user must have access to the relevant conversational session (via conversation_identifier) and submit at least one message.

#### Usage guidelines

To initiate or continue a conversation, the request must include:

- `conversation_identifier`: a unique session ID for continuity and message tracking
- `messages`: an array of one or more text messages, each with a value and type

The API returns a array of object with a type, message, and metadata.

- `type`: Type of the message — text, answer, or error.
- `message`: Main content of the response.
- `metadata`: Additional info depending on the message type.

> ###### Note:
> 
> * This endpoint is currently in Beta. Breaking changes may be introduced before the endpoint is made Generally Available.
> * This endpoint requires Spotter - please contact ThoughtSpot support to enable Spotter on your cluster.

#### Endpoint URL

```python
def send_agent_message(self,
                      conversation_identifier,
                      body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversation_identifier` | `str` | Template, Required | Unique identifier for the conversation (used to track context) |
| `body` | [`SendAgentMessageRequest`](../../doc/models/send-agent-message-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
conversation_identifier = 'conversation_identifier8'

body = SendAgentMessageRequest(
    messages=[
        'messages8'
    ]
)

result = ai_controller.send_agent_message(
    conversation_identifier,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Send Agent Message Streaming

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.13.0.cl or later</span>

This API allows users to initiate or continue an agent (Spotter) conversation by submitting one or more natural language messages.
To use this API, the user must have access to the relevant conversational session (via conversation_identifier) and submit at least one message.

#### Usage guidelines

To initiate or continue a conversation, the request must include:

- `conversation_identifier`: a unique session ID for continuity and message tracking
- `messages`: an array of one or more text messages, each with a value and type

Additionally, user can specify what tool can be included `conversation_settings` parameter, which supports:

- `enable_contextual_change_analysis` (default: false)
- `enable_natural_language_answer_generation` (default: true)
- `enable_reasoning` (default: false)

If the request is valid, the API returns a stream of messages in real time, including:

- `ack`: confirms receipt of the request
- `text / text-chunk`: content chunks, optionally formatted (e.g., markdown)
- `answer`: the final structured response with metadata and analytics
- `error`: if a failure occurs
- `notification`: notification messages for operation being performed

> ###### Note:
> 
> * This endpoint is currently in Beta. Breaking changes may be introduced before the endpoint is made Generally Available.
> * This endpoint requires Spotter - please contact ThoughtSpot support to enable Spotter on your cluster.
> * The streaming protocol uses Server-Sent Events (SSE)

#### Endpoint URL

```python
def send_agent_message_streaming(self,
                                body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendAgentMessageStreamingRequest`](../../doc/models/send-agent-message-streaming-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SendAgentMessageResponse`](../../doc/models/send-agent-message-response.md).

## Example Usage

```python
body = SendAgentMessageStreamingRequest(
    conversation_identifier='conversation_identifier2',
    messages=[
        'messages8'
    ]
)

result = ai_controller.send_agent_message_streaming(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Send Message

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.4.0.cl or later</span>

Allows sending a follow-up message to an ongoing conversation within the context of the metadata model.

Requires at least view access to the metadata object specified in the request.

#### Usage guidelines

The API requires you to specify the `conversation_identifier` in the request path, and a `metadata_identifier` and `message` string in the request body.

If the API request is successful, ThoughtSpot returns the session ID, tokens used in the conversation, and visualization type.

> ###### Note:
> 
> * This endpoint is currently in Beta. Breaking changes may be introduced before the endpoint is made Generally Available.
> * This endpoint requires Spotter - please contact ThoughtSpot support to enable Spotter on your cluster.

#### Endpoint URL

```python
def send_message(self,
                conversation_identifier,
                body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversation_identifier` | `str` | Template, Required | Unique identifier of the conversation. |
| `body` | [`SendMessageRequest`](../../doc/models/send-message-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[ResponseMessage]`](../../doc/models/response-message.md).

## Example Usage

```python
conversation_identifier = 'conversation_identifier8'

body = SendMessageRequest(
    metadata_identifier='metadata_identifier2',
    message='message6'
)

result = ai_controller.send_message(
    conversation_identifier,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Set NL Instructions

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.15.0.cl or later</span>

This API allows users to set natural language (NL) instructions for a specific data-model to improve AI-generated answers and query processing. These instructions help guide the AI system to better understand the data context and provide more accurate responses.

#### Usage guidelines

To set NL instructions for a data-model, the request must include:

- `data_source_identifier`: The unique ID of the data-model for which to set NL instructions
- `nl_instructions_info`: An array of instruction objects, each containing:
  - `instructions`: Array of text instructions for the LLM
  - `scope`: The scope of the instruction (`GLOBAL`). Currently only `GLOBAL` is supported. It can be extended to data-model-user scope in future.

The API returns a response object with:

- `success`: Boolean indicating whether the operation was successful

#### Instructions Scope

- **GLOBAL**: Instructions that apply globally for that data-model across the system

> ###### Note:
> 
> * To use this API, the user needs either edit access or SPOTTER_COACHING_PRIVILEGE on the data-model and they must use corresponding org related bearerToken where the data-model exists.
> * This endpoint is currently in Beta. Breaking changes may be introduced before the endpoint is made Generally Available.
> * Available from version 10.15.0.cl and later.
> * This endpoint requires Spotter — please contact ThoughtSpot Support to enable Spotter on your cluster.
> * Instructions help improve the accuracy and relevance of AI-generated responses for the specified data-model.

#### Endpoint URL

```python
def set_nl_instructions(self,
                       body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SetNlInstructionsRequest`](../../doc/models/set-nl-instructions-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`EurekaSetNlInstructionsResponse`](../../doc/models/eureka-set-nl-instructions-response.md).

## Example Usage

```python
body = SetNlInstructionsRequest(
    data_source_identifier='data_source_identifier2',
    nl_instructions_info=[
        NlInstructionsInfoInput(
            instructions=[
                'instructions1',
                'instructions2',
                'instructions3'
            ]
        )
    ]
)

result = ai_controller.set_nl_instructions(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Single Answer

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.4.0.cl or later</span>

Processes a natural language query and returns an AI-generated response based on a specified data model.

Requires at least view access to the metadata object specified in the request.

> ###### Note:
> 
> * This endpoint is currently in Beta. Breaking changes may be introduced before the endpoint is made Generally Available.
> * This endpoint requires Spotter - please contact ThoughtSpot support to enable Spotter on your cluster.

#### Endpoint URL

```python
def single_answer(self,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SingleAnswerRequest`](../../doc/models/single-answer-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`ResponseMessage`](../../doc/models/response-message.md).

## Example Usage

```python
body = SingleAnswerRequest(
    query='query6',
    metadata_identifier='metadata_identifier2'
)

result = ai_controller.single_answer(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Operation failed | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

