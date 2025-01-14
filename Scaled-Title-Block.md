The dimensions of a [[Title Block Pattern]] and all of the [[Box]]es it contains can be determined for a given [[Sheet Size Group]]. A Title Block Pattern is defined as a set of relative Box sizes. The actual Box sizes are determined by ratios relative to the [[Envelope Box]]. The extent of the Envelope Box is determined by choosing a size that works for a given Sheet Size Group and saving it as a Scaled Title Block.

### Identifiers
1. Title block pattern + Sheet size group

### Attributes

#### Size
The height and width of the Envelope Box for the given Sheet Size Group.

**Type:** Rect Size

#### Margin
The distance from the horizontal and vertical box boundary to any text content that must remain clear for all boxes in the Title Block Pattern (for the current scaling). This spacing is necessary for aesthetics and readability of the text content.

**Type:** HV Spacing `:: (H::distance, V::distance)`
