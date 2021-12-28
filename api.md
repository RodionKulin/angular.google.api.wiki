## cf-dynamic-sequential

**Summary**: Process integration GCS file to trigger workflow with bss upload and adgroups update.  
### main-fn
main handler description


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| message | <code>object</code> |  | Information about the user. |
| message.type | <code>string</code> |  | main-fn |
| [message.name] | <code>string</code> | <code>&quot;John Doe&quot;</code> | Optional name of the user with default value. |
| [message.email] | <code>string</code> |  | Optional email of the user. |

### secondary-fn
some-value handler description


| Param | Type | Description |
| --- | --- | --- |
| message |  | Information about the user. |
| message.type | <code>string</code> | secondary-fn |

