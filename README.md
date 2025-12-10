# AI Quiz Generation Agent - Configuration Guide

## Overview

The `quizPrompt_Config.txt` file allows you to customize AI-powered quiz generation from your educational materials. Simply edit the configuration values at the top of the file to match your needs.

---

## Quick Start

1. Open `quizPrompt_Config.txt`
2. Edit the **USER CONFIGURATION** section (lines 1-46)
3. Save the file
4. Use with your AI agent to generate quizzes

---

## Configuration Parameters

### Source Files

| Parameter | Description | Example |
|-----------|-------------|---------|
| `LESSON_PLAN_FILES` | Your lesson plan documents | `Unit1_LessonPlan.pdf` |
| `SLIDE_FILES` | Presentation slides | `Week3_Slides.pptx` |
| `REFERENCE_LINKS` | Optional URLs for extra content | `https://example.com/topic` |
| `LEARNING_OUTCOMES` | Learning objectives to assess | `LO1: Explain network concepts` |

### Quiz Settings

| Parameter | Description | Options |
|-----------|-------------|---------|
| `NUM_QUESTIONS` | Total number of questions | Any number (default: 10) |
| `PRIMARY_LANGUAGE` | Main quiz language | English |
| `SECONDARY_LANGUAGE` | Second language | Cantonese |
| `BILINGUAL_MODE` | Show both languages | `true` / `false` |
| `TARGET_AUDIENCE` | Student level | e.g., Secondary 4, University Year 1 |

### Question Types

| Parameter | Description | Default |
|-----------|-------------|---------|
| `MCQ_ENABLED` | Multiple Choice Questions | `true` |
| `MCQ_COUNT` | Number of MCQs | 5 |
| `TF_ENABLED` | True/False Questions | `true` |
| `TF_COUNT` | Number of T/F | 2 |
| `SA_ENABLED` | Short Answer Questions | `true` |
| `SA_COUNT` | Number of Short Answer | 2 |
| `FITB_ENABLED` | Fill in the Blank | `true` |
| `FITB_COUNT` | Number of Fill in Blank | 1 |

### Difficulty & Bloom's Taxonomy

| Parameter | Description | Options |
|-----------|-------------|---------|
| `DIFFICULTY_LEVEL` | Question difficulty | `Easy` / `Medium` / `Hard` / `Mixed` |
| `BLOOMS_LEVELS` | Cognitive levels to target | `Remember`, `Understand`, `Apply`, `Analyze`, `Evaluate`, `Create` |

### Output Options

| Parameter | Description | Options |
|-----------|-------------|---------|
| `EXPORT_FORMAT` | Output file format | `Word` / `PDF` / `CSV` |
| `INCLUDE_ANSWER_KEY` | Include answers | `true` / `false` |
| `INCLUDE_EXPLANATIONS` | Include rationale | `true` / `false` |
| `INCLUDE_WORD_BANK` | Word bank for FITB | `true` / `false` |
| `INCLUDE_GLOSSARY` | Bilingual glossary | `true` / `false` |

---

## Example Configurations

### Basic English Quiz (10 MCQ, Easy)

```
NUM_QUESTIONS           = 10
PRIMARY_LANGUAGE        = English
BILINGUAL_MODE          = false
MCQ_ENABLED             = true
MCQ_COUNT               = 10
TF_ENABLED              = false
SA_ENABLED              = false
FITB_ENABLED            = false
DIFFICULTY_LEVEL        = Easy
BLOOMS_LEVELS           = Remember, Understand
```

### Bilingual Mixed Assessment

```
NUM_QUESTIONS           = 15
PRIMARY_LANGUAGE        = English
SECONDARY_LANGUAGE      = Cantonese
BILINGUAL_MODE          = true
MCQ_COUNT               = 8
TF_COUNT                = 3
SA_COUNT                = 3
FITB_COUNT              = 1
DIFFICULTY_LEVEL        = Mixed
BLOOMS_LEVELS           = Remember, Understand, Apply, Analyze
```

### Advanced Evaluation Quiz

```
NUM_QUESTIONS           = 10
DIFFICULTY_LEVEL        = Hard
BLOOMS_LEVELS           = Analyze, Evaluate, Create
MCQ_COUNT               = 4
SA_COUNT                = 4
FITB_COUNT              = 2
INCLUDE_EXPLANATIONS    = true
```

---

## Bloom's Taxonomy Quick Reference

| Level | Action Verbs | Question Types |
|-------|--------------|----------------|
| **Remember** | Define, List, Recall | MCQ, T/F, FITB |
| **Understand** | Explain, Describe, Summarize | MCQ, Short Answer |
| **Apply** | Use, Demonstrate, Solve | MCQ, Short Answer |
| **Analyze** | Compare, Contrast, Examine | Short Answer, MCQ |
| **Evaluate** | Judge, Assess, Justify | Short Answer |
| **Create** | Design, Construct, Develop | Short Answer |

---

## Output Formats

### Word / PDF
- Quiz header with title, date, subject
- Instructions section
- Questions grouped by type
- Answer key on separate page

### CSV
Columns: `QuestionID | Type | Text_EN | Text_ZH | Options | Answer | Explanation | Blooms | Difficulty | LO`

---

## Tips for Best Results

1. **Provide Clear Learning Outcomes** - Better LOs lead to better-aligned questions
2. **Use Quality Source Materials** - Include comprehensive lesson plans and slides
3. **Match Difficulty to Audience** - Consider student level when setting difficulty
4. **Balance Question Types** - Mix different types for comprehensive assessment
5. **Review Generated Questions** - Always review AI output before use

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Too few questions generated | Add more source materials or reduce NUM_QUESTIONS |
| Questions too easy/hard | Adjust DIFFICULTY_LEVEL setting |
| Missing bilingual content | Set BILINGUAL_MODE = true |
| No explanations showing | Set INCLUDE_EXPLANATIONS = true |

---

## File Structure

```
quizPrompt_Config.txt
├── USER CONFIGURATION (Lines 1-46)
│   ├── Source Files
│   ├── Quiz Settings
│   ├── Question Types
│   ├── Difficulty & Bloom's
│   └── Output Options
│
└── SYSTEM PROMPT (Lines 47-221)
    ├── Purpose & Knowledge Base
    ├── Generation Rules
    ├── Bloom's & Difficulty Reference
    ├── Output Formats
    └── Example Output
```

---

## Support

For questions or issues, refer to the configuration parameters above or modify the values in the USER CONFIGURATION section of `quizPrompt_Config.txt`.

---

*Last Updated: December 2024*

