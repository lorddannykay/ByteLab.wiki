<div align="center">

# Welcome to ByteLab Wiki

**Your comprehensive guide to building AI-powered microlearning courses**

</div>

---

## Quick Navigation

| Section | Description |
|---------|-------------|
| [Getting Started](#getting-started) | Installation and setup guide |
| [Core Concepts](#core-concepts) | Understand how ByteLab works |
| [AI Providers](#ai-providers) | Configure your AI backend |
| [Templates](#templates) | Explore course templates |
| [API Reference](#api-reference) | Developer documentation |
| [FAQ](#faq) | Common questions answered |

---

## Getting Started

### Prerequisites

Before you begin, ensure you have:

- [ ] Node.js 18 or higher installed
- [ ] npm or yarn package manager
- [ ] API key from at least one AI provider

### Quick Install

```bash
git clone https://github.com/lorddannykay/ByteLab.git
cd ByteLab
npm install
npm run dev
```

### First Course in 5 Minutes

1. **Upload Sources** — Drop your PDF, DOCX, or text files
2. **Configure** — Set title, audience, and style preferences  
3. **Generate** — Let AI create your course structure
4. **Preview** — Review and edit the generated content
5. **Export** — Download as HTML, SCORM, or ZIP

---

## Core Concepts

### RAG Pipeline

ByteLab uses Retrieval-Augmented Generation to create contextually aware content:

```
Documents → Chunking → Embeddings → Vector Store → Retrieval → Generation
```

### Course Structure

```
Course
├── Metadata (title, description, duration)
├── Stages
│   ├── Stage 1
│   │   ├── Content blocks
│   │   ├── Quiz elements
│   │   └── Interactive components
│   ├── Stage 2
│   └── ...
└── Export formats (HTML, Video, Podcast, SCORM)
```

---

## AI Providers

ByteLab supports multiple AI providers. Configure one or more in your `.env.local`:

### Together AI (Recommended)

```env
TOGETHER_API_KEY=your_key_here
```

**Models used:**
- Embeddings: BAAI/bge-large-en-v1.5
- Generation: Llama/Mixtral models
- Reranking: Llama-Rank-V1

### OpenAI

```env
OPENAI_API_KEY=your_key_here
```

**Models:** GPT-4, GPT-4 Turbo, GPT-3.5 Turbo

### Anthropic

```env
ANTHROPIC_API_KEY=your_key_here
```

**Models:** Claude 3.5 Sonnet, Claude 3 Opus/Haiku

---

## Templates

### Course Templates (14 Styles)

| Category | Templates |
|----------|-----------|
| **Professional** | Modern, Corporate, Academic |
| **Creative** | Magazine, Storybook, Creative |
| **Technical** | Minimal, Dashboard, Print-Ready |
| **Themed** | Gaming, Dark Mode, Timeline |
| **Classic** | Classic, Card-Based |

### Starter Templates (10 Use Cases)

- Compliance Training
- Product Training
- Employee Onboarding
- Sales Enablement
- Technical Tutorial
- Safety Training
- Process Documentation
- Customer Education
- Soft Skills
- Quick Reference

---

## API Reference

### Key Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/upload` | POST | Upload source documents |
| `/api/generate/outline` | POST | Generate course outline |
| `/api/generate/content` | POST | Generate stage content |
| `/api/export` | POST | Export course package |
| `/api/export/scorm` | POST | Export as SCORM package |

### Example: Generate Course

```javascript
const response = await fetch('/api/generate/content', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    outline: courseOutline,
    config: {
      style: 'modern',
      includeQuizzes: true,
      language: 'en'
    }
  })
});
```

---

## FAQ

<details>
<summary><b>What file formats can I upload?</b></summary>

ByteLab supports:
- PDF documents
- Word documents (.docx)
- Text files (.txt)
- Markdown files (.md)
- URLs (web pages)

</details>

<details>
<summary><b>How do I switch between AI providers?</b></summary>

ByteLab automatically detects available providers based on your environment variables. You can also switch providers in the UI settings panel.

</details>

<details>
<summary><b>Can I customize the generated content?</b></summary>

Yes! After generation, you can:
- Edit text directly in the visual editor
- Add/remove content blocks
- Modify quiz questions
- Change styling and colors
- Regenerate specific sections

</details>

<details>
<summary><b>What is SCORM export?</b></summary>

SCORM (Sharable Content Object Reference Model) is a standard for e-learning content. ByteLab exports SCORM 1.2 packages that work with most Learning Management Systems (LMS).

</details>

---

## More Resources

- [GitHub Repository](https://github.com/lorddannykay/ByteLab)
- [Report Issues](https://github.com/lorddannykay/ByteLab/issues)
- [Contributing Guide](https://github.com/lorddannykay/ByteLab#contributing)

---

<div align="center">

**Part of the ByteVerse ecosystem**

*One seed. Infinite ways to learn.*

</div>