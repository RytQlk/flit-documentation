# 03 — Chat & Document Analysis

Flit provides authenticated, persistent chat for everyday enterprise
productivity, multi-turn reasoning, retrieval, and multimodal document analysis.

---

## Selecting a Model or Tier

At the top of the chat stage, the model picker offers three operational modes:

1. **`Flit — Automatic` (`auto`)** *(Default)*:
   Flit automatically evaluates your prompt using the active classification pipeline and directs it to the most cost-effective tier (`low`, `medium`, or `high`) capable of answering your request.
2. **Explicit Tiers (`low`, `medium`, `high`)**:
   Select an explicit tier when you know the required complexity in advance:
   - `low`: Quick summaries, greetings, grammar correction, translation.
   - `medium`: Content generation, business correspondence, structured research.
   - `high`: Deep code synthesis, architecture design, multi-stage logic proofs.
3. **Specific Deployments**:
   If enabled for your account or team, select pinned upstream deployments directly (e.g., `gpt-4o-prod`, `claude-3-5-sonnet`).

---

## Supported File Attachments

Attach documents to your conversation using the paperclip attachment icon or by dragging files directly into the prompt box:

| File Type | Extensions | Parsing Mechanism | Handling Details |
| :--- | :--- | :--- | :--- |
| **PDF Documents** | `.pdf` | Browser extraction | Extracted text is included in the request and retained with chat history. |
| **Spreadsheets** | `.xlsx`, `.csv` | Tabular extraction | Sheets are converted into structured text for the model. |
| **Word Documents** | `.docx` | Document extraction | Paragraph and document text is included in context. |
| **Text & Code Files** | `.txt`, `.json`, `.md`, `.py`, `.ts`, `.sh`, `.yaml` and other supported text types | Text extraction | Text is included with the submitted message. |
| **Images** | `.png`, `.jpg`, `.jpeg`, `.webp` | Vision input | Uploaded images are sent only to models that support image inputs. |

History retains extracted document text and uploaded images, not every original
document binary. Images are limited to 8 MiB each, with up to eight attachments
per message. Provider and conversation payload limits still apply.

---

## Conversation Management

- **Chronological Grouping**: The sidebar groups saved threads into **Today**, **Previous 7 Days**, and **Earlier**.
- **Renaming & Deleting**: Automatically assigns a title from the first prompt turn; threads can be manually renamed or removed.
- **Account Persistence**: Conversations are stored in PostgreSQL for the signed-in Flit account and are available across sessions and devices. Ownership is checked on every read and save.
- **Keyboard Shortcuts**:
  - `Enter`: Submit prompt.
  - `Shift + Enter`: Insert new line without sending.
  - `Esc`: Dismiss active dropdowns, model selector, or file previews.

---

## Visual Theme & Typography

Controls at the bottom of the chat sidebar allow personal styling adjustments:
- **Theme Cycle**: System (OS default), Light, and Dark modes.
- **Font Size Adjustments**: Increment (`A+`) or decrement (`A−`) font size by up to 6 points from the baseline to accommodate display preferences.

Generated Mermaid diagrams and charts can be downloaded as SVG. Displayed
images can be downloaded in their original supported format. Remote hosts may
block image downloads through browser CORS policy, and expired links must be
regenerated.

---

## Next Steps

- For administrators: Configure model routing in [MODEL_ADMINISTRATION_AND_TIERS.md](MODEL_ADMINISTRATION_AND_TIERS.md).
- Learn how automatic routing decisions are made in [AUTOMATIC_REQUEST_CLASSIFICATION.md](AUTOMATIC_REQUEST_CLASSIFICATION.md).
