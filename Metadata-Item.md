A unit of information such as `Title` or `Version` that is typically displayed either in a designated area like a title block or somewhere around the perimeter of a diagram.


### Identifiers
1. Name

### Attributes

#### Name
A name that reflects the content to be inserted in a Frame such as `Modification date`, `Author`, `Organization Logo`.

**Type:** Metadata Name, based on Name

#### Media
Two types of media are supported for metadata content, text and images. Items like `Author`, `Version`, and so forth are typically text while `Organization logo` would probably be an image.

We delegate any file or graphics specific handling based on the type of media to the Tablet domain.

**Type:** Image_Text `:: [ image | text ]`