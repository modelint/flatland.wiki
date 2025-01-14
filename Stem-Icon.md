An icon rendered on the Diagram on one end of a Stem.

### Identifiers
1. End + Stem + Connector

Since the **End** attribute takes on only two values, it effectively limits the number of instances with the same **Stem** and **Connector** values to two. And this is why [[R61]] has many multiplicity on the association.

### Attributes

#### End

An Stem Icon can be displayed either at the root or vine end of a Stem. For example, a solid dot icon is drawn at the vine end of a `to initial state` Stem Position whereas a hollow arrow head is drawn at the root end of that very same Stem Position.

**Type:** Root_Vine :: `[ root | vine ]`

#### Location

The lower left corner of the icon bounding box in diagram coordinates

**Type:** Position

#### Size

The total size of the bounding box surrounding the displayed icon.

**Type:** Rect Size