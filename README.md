# 📚 Print Book Design Agent Skill

<div align="center">
  <p><strong>An advanced AI Agent Skill for automating print book design, typesetting, and production.</strong></p>
  <p>
    <a href="https://github.com/akeelbuilds/print-book-design/stargazers"><img src="https://img.shields.io/github/stars/akeelbuilds/print-book-design?style=social" alt="GitHub stars"></a>
  </p>
</div>

## 📖 Overview

The **Print Book Design** skill is a comprehensive "house standard" designed for AI agents (like Claude, Gemini, or ChatGPT) to apply professional print-design rules when laying out, specifying, or reviewing any printed book. 

Whether you're working on children's picture books, complex workbooks, text-led paperbacks, or print-ready PDFs for Amazon KDP and IngramSpark, this skill equips your agent with deep domain knowledge of physical print constraints, saving you countless hours of trial and error.

## ✨ Key Capabilities

- **Page Geometry & Margins**: Calculates precise trim sizes, mirrored margins, gutters, bleed, and creep for various page counts and binding types.
- **Color & Ink Management**: Enforces strict CMYK percentages, rich black builds, total-ink limits, and provides rules for creating affordable black-and-white "twin" editions.
- **Typography & Hierarchy**: Applies print-optimized type scales, leading, measure, and widows/orphans control.
- **Structural Integrity**: Manages front-matter order, folios (page numbers), running heads, and accurate Table of Contents generation.
- **KDP Cover Compliance**: Automatically computes spine widths based on paper caliper and page count, ensuring full-wrap cover PDFs meet strict print-on-demand specs.
- **Production Toolchain**: Guides the agent through code-based typesetting (using `python-docx`, `LibreOffice`, `PyMuPDF`) for when professional layout software isn't available.

## 🚀 How to Use

To use this skill with your AI agent, you can include the `SKILL.md` and the `references/` directory in your agent's knowledge base or prompt it to read the guidelines before embarking on a print design project.

The agent will use this repository as a physical user interface standard, ensuring that screen conventions (RGB, hex, pixel margins) are replaced with true print equivalents.

## 📂 Repository Structure

- `SKILL.md`: The core instruction file and prompt for the AI agent.
- `references/`: Detailed markdown files containing tables, formulas, and deep-dives into specific print domains (e.g., KDP compliance, margins, typography).

## ⭐️ Support the Project

If you find this skill helpful for your publishing or agentic workflows, please consider giving this repository a **star**! It helps others discover the project and encourages further development. 

---
*Built with precision for physical print.*
