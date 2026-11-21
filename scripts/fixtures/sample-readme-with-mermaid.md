# 导入示例

图表前后的正文不得成为图表内容。

```mermaid
flowchart TD
  request["Request"] --> gateway("Gateway")
  gateway --> service["Service"]
```

图表之间的更多正文。

```mermaid
sequenceDiagram
  actor User
  participant API as API Gateway
  participant DB as Database
  User->>API: Submit order
  activate API
  alt Valid order
    API->>DB: Save order
    DB-->>API: Saved
  else Invalid order
    API-->>User: Reject
  end
  deactivate API
  Note right of API: One ordered interaction
```