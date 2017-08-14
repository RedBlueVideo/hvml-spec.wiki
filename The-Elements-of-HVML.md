## The `hvml` element

This is the root node. Limit one per document. Required.

### Contexts

- Documents

### Content Attributes

- XML Root Node Attributes (e.g. `xmlns`)
- XML Global Attributes (e.g. `xml:id`)

### Examples

1. A barebones configuration.

   **Note:** Although this is conforming, this does not provide much context for the document’s contents, and is not recommended in most cases.

   ```xml
   <hvml></hvml>
   ```
2. A configuration setting document language to English.

   ```xml
   <hvml xml:lang="en"></hvml>
   ```
3. A configuration specifying the HVML namespace, and setting document language to French.
   
   **Note:** This is the recommended minimum configuration (with document language set appropriately).

   ```xml
   <hvml xmlns="http://vocab.nospoon.tv/ovml#" xml:lang="fr"></hvml>
   ```
## The `group` element

An arbitrary grouping.

### Contexts

- As a child of `hvml`
- As a child of `group`
- As a child of `glossary`

### Content Attributes

- XML Global Attributes (e.g. `xml:id`)
- `type`
   - **Type:** `xs:string`
   - **Possible values:**
     - `series`
     - As a child of `glossary`: `profanity | nudity | sex | violence | drugs | scale`

### Examples

1. Denoting an episodic television show.

   ```xml
    <group xml:id="hughs-vlog" type="series">
      <!-- … -->
    </group>
   ```
2. Denoting a distinct “season” or “series” of an episodic television show.
  
   ```xml
   <group xml:id="hughs-vlog" type="series">
     <group xml:id="season-01" type="series">
       <!-- … -->
     </group>
   </group>
   ```
3. Denoting a group of content rating classifications.
  
   ```xml
   <group type="profanity">
     <rating code="L-" maturity="0" color="green">
       <title>No strong language</title>
       <description>Content rated No strong language should be free of any strong, coarse, or other potentially offensive language. Even mild cursing such as "hell" and "damn" or words that are bleeped should be rated as L or L+.</description>
     </rating>
     <rating code="L" maturity="0.5" color="yellow">
       <title>Strong language</title>
       <description>Content rated L may contain some expletives and profanity; however such words should be infrequent and not used in a sexual context. Content with expletives and profanity that have been bleeped should be rated L as well. An L may also indicate suggestive dialog, sexual innuendo, or other discussion of adult themes. Other L-rated speech may include the expression of strong views and opinions that viewers are likely to find offensive, disreschemetful, or otherwise controversial.</description>
     </rating>
     <rating code="L+" maturity="1" color="red">
       <title>Explicit language</title>
       <description>Content rated L+ may contain persistent use of expletives and profanity. It may also include coarse and vulgar dialogue that is sexually explicit.</description>
     </rating>
   </group>
   ```