Before reading this page, make sure you have read [Getting Started](Getting-Started) and created a `Character Database` asset full of `Character` assets.

Similar to the development pipeline of creating a *Character Database* and a collection of *Character* assets, DREditor requests a *Presents Database* asset which references all created *Present* assets for your project.

## Presents Editor

DREditor allows you to customize free-time event related gift/present data. 

![]()

The *Present* assets contain several properties that are often seen in canonical Danganronpa games. Currently DREditor allows you to provide:
* The present *Name*
* The present *Description*
* The present *Index*
* The present's list of concepts called *Student Reaction*s. These allows you to determine how each *Student* will react to a certain gift (whether they love, like, indifferent, or dislike it).

The Present editor will look like the following image:
![](https://i.gyazo.com/0755d7f3601bfe15eb9943cb9e9a30e9.png)

Following the first few text fields, you'll find an image preview of your Present. Selection of your present image is also done here. It's important to note that this field accepts a Unity *Sprite* and **_not_** a Unity *Texture2D*. For efficient storage of your presents on the CPU and GPU, you should consider using a Sprite Sheet to store multiple present images in a single file on your hard drive.

Below the *Present* image preview will be a list of *Student Reaction*s, which is represented by a *Student* asset-Reaction Level enum pair. Select the "Add Student Reaction" button at the bottom to add a *Student Reaction*. From there, select the appropriate *Student* and Reaction level for the given Present.

The Present Database editor will look like the following image:
![](https://gyazo.com/08a36cac0ef25663154e6450bfbb1cbe.png)

Here, you will be presented with the current count of your presents stored in the database. To add a *Present* to the collection, simply press the "Add New Present" button and fill out the field with the appropriate *Present* asset.

DREditor does not currently provide a script that implements and executes logic from *Present*/*PresentDatabase* assets. Each project is different and may have different needs, but here's the overall idea of how these present assets may be used in a script.

Note: This is non-tested pseudocode. Used to just give a general guide of how to use *Present* assets.
```csharp
using System.Collections.Generic;
using UnityEngine;

using DRPresent = DREditor.PresentEditor.Present;

[System.Serializable]
public class PresentWithQuantity
{
    public DRPresent present;
    public int quantity;
    public bool hidden = true;

    public void Unlock()
    {
        hidden = false;
    }
}

public class PresentInventory : MonoBehaviour
{
    [SerializeField]
    private List<PresentWithQuantity> presentInventory = null;

    public void AddPresent(DRPresent incpresent)
    {
        foreach(var presentQ in presentInventory)
        {
            var present = presentQ.present;
            if(present == incpresent)
            {
                presentQ.quantity++;
                return;
            }
        }

        var newPresent = new PresentWithQuantity() { present = incpresent, quantity = 1 };
        newPresent.Unlock();
        presentInventory.Add(newPresent);
    }
}
```