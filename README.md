# AI Marketing Agent (n8n Workflow)

An AI-powered internal marketing agency assistant built on **n8n** and accessible through **Telegram**. The agent accepts both **text** and **voice** instructions to generate and iteratively edit marketing visuals, automatically backing up assets to **Google Drive** and logging activity to **Google Sheets**.

> **Project Status:** Active Prototype (Phase 1 Completed — Image Generation, Image Editing, Voice/Text Routing, & Logging). Content creation modules (LinkedIn, Blog, Video/Presentation) and Image Search are currently under development.

---

## Project Scope & Implementation Status

### Implemented & Demonstrated
- **Telegram Bot Interface (`nlrbot`):** Interactive chat interface supporting text prompts and voice notes.
- **Multimodal Input Routing:** n8n `Switch` node detects input type and routes accordingly:
  - **Voice:** Downloads Telegram voice files and transcribes them into text.
  - **Text:** Extracts and normalizes incoming text prompts.
- **Marketing Team AI Agent:** Orchestrated using an OpenAI Chat Model, `Think` reasoning tool, and `Simple Memory` for multi-turn context awareness.
- **Image Creation (`Create Image`):** Generates promotional social media banners from natural language text prompts.
- **Image Editing (`Edit Image`):** Modifies existing generated assets using conversational follow-up instructions (e.g., updating taglines via voice message while preserving layout and branding).
- **Automated Storage & Logging:**
  - Uploads generated/edited `.png` assets directly to **Google Drive**.
  - Appends execution records to **Google Sheets** (`Marketing team log 2`) with columns: `Title`, `Type`, `Request`, `ID`, `Link`, and `Post`.

### Pending / Undone Development
- [ ] **LinkedIn Post Generation** (`LinkedIn Post` tool)
- [ ] **Blog Post Generation** (`Blog Post` tool)
- [ ] **Video / Presentation Generation** (`Video` tool)
- [ ] **Image Search Integration** (`Search Image1` node — currently disabled/unconnected)

---

## Workflow Architecture

```text
Telegram Trigger
   │
   ▼
Switch (Voice vs. Text)
   ├── Voice ──► Download Voice File ──► Transcribe Audio ──┐
   └── Text  ──► Set "Text" ────────────────────────────────┤
                                                            ▼
                                                 Marketing Team Agent
                                            (OpenAI + Think + Simple Memory)
                                                            │
                                      ┌─────────────────────┴─────────────────────┐
                                      ▼                                           ▼
                            Image Creation Tools                         Google Drive & Sheets
                       (Create Image / Edit Image)                     (Save PNG + Append Log Row)
                                      │
                                      ▼
                            Telegram Output Node
                     (Send Image + Download Drive Link)
