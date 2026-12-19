# Vector stores and retrieval

Flit can register an existing vector store or search index and make it
selectable for authorized Chat requests. Registration does not create, ingest,
or modify the provider's underlying collection or index.

Supported registration types include OpenAI, Valkey, Milvus, PostgreSQL
pgvector through the LiteLLM connector, and Azure AI Search in ACL or Non-ACL
mode. The form shows only the fields relevant to the selected provider.

## Register a store

1. Open **Models & providers → Vector Stores**.
2. Select **Add vector store**.
3. Choose the provider and access mode.
4. Enter the existing store, collection, connector, or index identifier.
5. Enter the endpoint, schema fields, embedding configuration, and write-only
   credentials required by that provider.
6. Save the registration.
7. Use the **Test** workspace when the provider supports an administrative
   search test.

Changing provider, endpoint, credentials, or provider schema requires replacing
the registration. The ordinary edit flow changes only safe display metadata.

## Grant access

A registered store is not automatically available to everyone. Grant it to the
intended users, Teams, or virtual keys. Effective access combines direct user
grants with active Team and assigned-key grants.

The Gateway validates every requested store. If any requested ID is unknown or
unauthorized, the complete request is rejected rather than silently retrieving
from a subset. A store cannot be deleted while grants still depend on it; the
confirmation identifies dependent registrations that must be removed first.

## Use retrieval in Chat

In Chat, open the vector-store selector and choose one or more stores from the
available personal or Team scope. Flit retrieves context from the selected
stores before making one model call with the combined context.

If access changes while a conversation is open, refresh the available catalog
and choose an authorized store before retrying.

## Azure AI Search modes

- **ACL mode** uses the signed-in user's delegated Microsoft authorization and
  requires Microsoft Entra sign-in. It never downgrades to Non-ACL access.
- **Non-ACL mode** uses the registered service credential. Every Flit identity
  granted this store can retrieve whatever that service credential can read;
  Azure document-level user ACLs are not applied.

ACL failure mode can stop the request or bypass a failed store while retaining
successful retrieval from other selected stores. Choose bypass only when that
partial-result behavior is acceptable.

The administrative test cannot prove delegated ACL retrieval because it does
not have an end user's delegated token. Test ACL behavior through a signed-in
user with representative index permissions.

## Operational guidance

- Validate the provider schema, retrievable fields, vector field, and embedding
  compatibility before registration.
- Keep service credentials write-only and rotate them through the supported
  replacement workflow.
- Use HTTPS endpoints and least-privilege provider permissions.
- Monitor access denials, delegated-token failures, timeouts, partial bypasses,
  and provider/schema errors.
- Source links depend on retrievable source fields containing usable HTTPS URLs;
  a URL mentioned only inside chunk text is not treated as a trusted source.

