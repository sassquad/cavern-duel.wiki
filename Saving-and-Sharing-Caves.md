## Saving a cave

![The editor window's menu, with the Save box open: the cave file icon, the file's name and OK](images/editor/save-box.png)

Click **Menu** over the editor window and move to **Save**. Then either drag the cave file icon to a folder, or edit the name (a full path, such as `ADFS::HardDisc4.$.Games.!CavenDuel.Screens.MyCave`) and click **OK**. Pressing F3 doesn't open the Save box.

- **Both players must be placed** first. If they aren't, the editor says which is missing and doesn't save.
- **If the file already exists,** the editor asks before replacing it.
- **Cave files are file type &022,** shown as `CaveFile`.

![The box shown when quitting with unsaved changes: 1 CaveFile edited but not saved, with Save file, Discard file and Cancel request](images/editor/unsaved.png)

If you quit with unsaved changes, the editor asks whether to **save the file**, **discard** the changes or **cancel**. It also asks before opening another cave over unsaved changes.

## Playing your cave

- **From the game's menu:** save the cave into the `Screens` folder inside `!CavenDuel` (hold Shift and double-click `!CavenDuel` to open it). Then click **Load cave** on the game's main menu and choose it. Only cave files show in the list.
- **From the desktop:** drag the cave file to the game's icon on the icon bar, or double-click it while the editor isn't running.
- **Every time:** the game loads `Screens.Default` when it starts. To make your cave the one that loads first, save it as `Default` (keep a copy of the original).
- **Over a network:** only the host needs the cave. It's sent to the other player when the game starts. See [[Network Play]].

## Protected caves

Some of the included caves, such as **Complex** and **MontMyrder**, are protected. When you open one, the editor says so, and you can look at it but not change or save it: the Game Icons window doesn't open, and clicks in the editor window do nothing.

A protected cave file starts with `#` instead of the usual `*`. See [[Cave File Format]].

## Discs and archives

You can't save caves into a read-only archive (such as one opened with a read-only version of ArcFS) or onto a CD-ROM. Copy `!CavenDuel` and `!CavernEd` to a writable disc first. If the disc is write-protected, the editor asks you to write-enable it.

## Sharing your caves

Caves you design are yours to share, free of copyright: on websites, discs, or a magazine's cover disc, as public domain. The only rule is that you can't sell them, or make money from them.

## Changing the cave file type

Cave files use file type &022. If another program on your machine uses &022 too, you can change the type Cavern Duel uses. You'll need Paint, a text editor and a template editor such as FormEd or TemplEd.

1. In Paint, open the `!Sprites` file inside `!CavernEd`. Rename the sprites `file_022` and `small_022`, putting your new type in place of `022`. Save the file, and do the same with `!Sprites22`.
2. Change `022` to your new type in the `!Boot` and `!Run` files.
3. Change every `022` in the editor's `!RunImage` (a search and replace is easiest).
4. In the template editor, open both template files in `!CavernEd` (`Templates` and `2DPlates`), find the Save box in each, and change its icon's sprite name from `file_022`.
5. Make the same changes in `!CavenDuel`: its `!Sprites` and `!Sprites22`, its `!Boot` and `!Run`, `&022` in `PROCloadnewfile` in its `!RunImage`, and `&022` in `PROCloadnewcaves` in `Game`.

Repeat with another type if your new one clashes too. Existing cave files need their type changing to match, with Filer's **Set type**.
