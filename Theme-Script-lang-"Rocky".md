This is a interpreted programming language that I'm making and going to utilize to make themes on note, heres an example of how you would write a simple theme with rocky.

```
func note(){
    note.Background("BLACK");
    editor = note.NewTheme("Note Dark");
    editor.NewKeyword(Extension: ".py", KeyWord: "for", Color: "BLUE");
    editor.NewKeyword(Extension: ".py", KeyWord: "while", Color: "#383CC1");
}
```
Here is another example:
```
func note(){
    note.Background("BLACK");
    editor = note.NewTheme("Note Dark");
    
    list $keywords = ["for", "while", "def"]

    loop ($keywords){
        editor.NewKeyword(Extension: ".py", KeyWord: $keywords[$loop], Color: "#383CC1");
    }
}
```