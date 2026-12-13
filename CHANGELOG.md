# Changelog

## 1.8.0

- Add Responses audio and hosted or client video understanding on gpt-6.3-astra. Support a custom Responses provider option key and control automatic encrypted reasoning with previousResponseId. Classify overload and quota errors that follow Responses stream acceptance.
  Compatibility: Chat and dated snapshots do not acquire media support. Clients fulfill video metadata and read calls. Client execution defaults to stateless requests without a conversation and rejects previousResponseId.
