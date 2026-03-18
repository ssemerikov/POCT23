# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

POCT23 is a binary classification project. The goal is to build a model that identifies a person (Semerikov) based on visual features extracted from a video call screenshot.

## Data

Source data lives in `data/2026_03_.ods` (OpenDocument Spreadsheet). Structure:

| Column | Meaning | Encoding |
|--------|---------|----------|
| x1 | Кучерявість (hair curliness) | 1=є, 0=не впевнений, -1=немає |
| x2 | Вуса (mustache) | 1=є, -1=немає |
| x3 | Чорна футболка (black t-shirt) | 1=є, 0=не впевнений, -1=немає |
| y | Target: is Semerikov | 1=так, -1=ні |

3 samples, 3 features. Reference image: `data/Screenshot from 2026-03-18 14-09-05.png`.

## Language

Project language is Ukrainian. Commit messages, data labels, and documentation use Ukrainian.

## Reading the ODS file

```python
import pandas as pd
df = pd.read_excel('data/2026_03_.ods', engine='odf')
```
