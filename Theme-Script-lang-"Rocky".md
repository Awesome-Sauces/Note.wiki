This is a interpreted programming language that I'm making and going to utilize to make themes on note, heres an example of how you would write a simple theme with rocky.

### NoteDark.rocky
```
Background("BLACK");
editor.NewKeyword(Extension: ".py", KeyWord: "for", Color: "BLUE");
editor.NewKeyword(Extension: ".py", KeyWord: "while", Color: "#383CC1");
```
Here is another example:

### NoteDark.rocky
```
Background("BLACK");
    
list $keywords = ["for", "while", "def"]

loop ($keywords){
    NewKeyword(Extension: ".py", KeyWord: $keywords[$loop], Color: "#383CC1");
}
```