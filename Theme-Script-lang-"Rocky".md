This is a interpreted programming language that I'm making and going to utilize to make themes on note, heres an example of how you would write a simple theme with rocky.

### NoteDark.rocky
```
Background("BLACK");
NewKeyword(Extension: ".py", KeyWord: "for", Color: "BLUE");
NewKeyword(Extension: ".py", KeyWord: "while", Color: "#383CC1");
```
Here is another example:

### NoteDark.rocky
```
Background("BLACK");

struct keyword{
    string Extension
    string KeyWord
    string Color
};

list $keywords = [keyword(".py", "for", "#38CC1"), keyword(".py", "while", "#38CC1"), keyword(".py", "def", "#38CC1")]

loop ($keywords){
    NewKeyword(keywords[$loop]);
};


```