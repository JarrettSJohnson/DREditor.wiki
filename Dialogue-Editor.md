Before reading this page, make sure you have read [Getting Started](Getting-Started) and created a `Character Database` asset full of `Character` assets.

## Dialogue Editor

DREditor provides a powerful visual-based dialogue editor that allows you to customize many components of the dialogue to maximize flexibility and edit-ability. We provide two types of Dialogues: `Dialogue` assets (for Daily life) and `Trial Dialogue` assets (for Trials; may not be available depending on your version of DREditor). To create a Dialogue asset, we'll create it via the project menu: `Create` > `DREditor` > `Dialogues` > `Dialogue`. Creating an empty dialogue asset will yield an empty editable asset:

![](https://i.imgur.com/mw0VmLf.png)

The `Dialogue` assets are essentially just a list of `Dialogue Line`s, and virtually all of the customization will lie there. Clicking on the `New Line` button will display several buttons and fields.

![](https://i.imgur.com/rA2owN7.png)

First button will show a drop-down menu of the `Character`s' full name. This will obviously be the character which is speaking this line (`Speaker` variable in C#). The following button below it is an optional alias drop-down for exceptional cases where the name of the character is not used (e.g. using "???" as a name). Sounds and events follow this button and can be played when this line is approached.

To the right of these buttons is a `Texture2D` display where you can select the character expression. You may select `<No change>` (default option) if you don't want the expression to change. Following this to the right is a text field where the main dialogue text goes. User should take note of their projects character limit before populating these fields.

![](https://i.imgur.com/YnaAfrY.png)

DREditor does not currently provide a script that implements and executes logic from dialogue assets. Each project is different and may have different needs, but here's the overall idea of how these dialogue assets may be used in script.

Note: This is non-tested pseudocode. Used to just give a general guide of how to use dialogue assets.
```csharp

using DRDialogue = DREditor.DialogueEditor.Dialogue;

public class DialogueController : MonoBehavior
{
  [SerializeField]
  private DRDialogue dialogue = null;
  int currLine = -1;

  //Your process methods can go here. Implement these
  private void ProcessXXX()
  {
    // ...
  }
  public void RunNextLine()
  {
    currLine++;
    var line = dialogue.Lines[i];
    if (currLine >= dialogue.Lines.Count) { EndDialogue(); }
    var line = dialogue.Lines[i];
    ProcessStudent(line.Speaker);
    ProcessExpression(line.Expression);
    ProcessEvents(line.Events);
    ProcessSFXs(line.SFX);
  }
}
```