# Chat and document attachments

Flit Chat provides authenticated, persistent conversations using Automatic
routing, an explicit tier, or a deployment available to the signed-in user.

## Start a conversation

1. Open **Chat** and start a new conversation.
2. Select **Flit — Automatic**, an explicit tier, or an available deployment.
3. Enter a prompt and send it.

Automatic routing uses the active classifier. An explicit tier bypasses
classification and is useful for model validation or when the required
capability is already known.

Conversations are stored in PostgreSQL for the signed-in account and can be
renamed or deleted from the sidebar. Flit checks ownership whenever history is
read or saved.

## Attach files

Use the attachment control or drag supported files into the composer. Beta.6
supports common PDFs, Word documents, spreadsheets, text/code files, and image
formats shown by the file picker.

Document text is extracted and included in conversation context. Images are
sent as vision input only when the selected model supports them. History keeps
the extracted content and uploaded images rather than retaining every original
document binary.

Each image is limited to 8 MiB and a message can contain up to eight
attachments. Provider context limits still apply, so split very large documents
or reduce conversation history when an upstream model rejects the payload.

Do not attach material that your organization's provider, retention, and
guardrail policies do not permit.

## Response behavior

Responses are saved progressively. If generation is interrupted, Chat marks
the response incomplete rather than presenting it as complete. You can stop an
active generation and retry when appropriate.

`Enter` sends a prompt and `Shift+Enter` inserts a new line.

Rendered Mermaid diagrams can be downloaded as SVG. Displayed images can be
downloaded when the source permits it; remote CORS policy or expired provider
links can prevent the download.
