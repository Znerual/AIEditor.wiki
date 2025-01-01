### Overview

Eddy's document structuring feature helps users organize their documents by automatically generating an outline or restructuring the content based on a provided outline. This feature is particularly useful for long or complex documents.

### How it Works

1. **Structure Extraction:**
    -   The user can upload a document or provide a text description of the desired structure.
    -   The `StructureManager` uses a language model to analyze the input and extract a structural outline.
    -   The outline is represented using Markdown headings (e.g., #, ##, ###) to indicate different levels of the structure.
2. **Structure Application:**
    -   If the user accepts the extracted structure, Eddy applies it to the document.
    -   The `StructureManager` uses a language model to restructure the document's content according to the outline.
    -   The content is rearranged to match the headings in the outline, but the original text is preserved as much as possible.

### Implementation Details

-   **`StructureManager`:** This class handles the extraction and application of document structures.
    -   `extract_structure(text)`: Extracts the structure from a given text.
    -   `apply_structure(document, structure)`: Applies the structure to a document.
-   **Language Model:** A "slow" language model is used for structure extraction and application due to the complexity of these tasks.
-   **User Interaction:**
    -   Users can upload a document or paste a structure description to initiate structure extraction.
    -   Users are presented with the extracted structure and can choose to accept or reject it.
    -   If accepted, the structure is applied to the document, and the changes are reflected in the editor in real-time.

### Example

**Input Document:**

```
This is a document about cats. Cats are felines. They have fur. Some cats are long-haired. Some cats are short-haired. Cats are carnivores. They eat meat.
```

**Extracted Structure:**

```
# Cats
## Characteristics
### Physical
#### Fur
### Diet
```

**Restructured Document:**

```
# Cats

## Characteristics

### Physical

#### Fur

Some cats are long-haired. Some cats are short-haired.

### Diet

Cats are carnivores. They eat meat.

This is a document about cats. Cats are felines. They have fur.
```

---