### Current Design

Yes, the current design of Notes is (heavily) inspired by Apple Mac OS X Yosemite Notes app. The thing is, from the very start we knew Notes will evolve to a different and better design. Our intention was to make a great note-taking app, so people will come aboard to help make the true promise, the true vision of Notes to come true.  And so, one of the ways we saw that would help us get there is to use some of the design decisions of Apple's note-taking app. It is not creating a Mac OS X like app (or any other app) that motivates us. It's our belief of creating wonderful writing experience that motivates us, which will fully come to its fulfillment in the [[Future]] versions.

![notes](https://cloud.githubusercontent.com/assets/16375940/14313739/ea9fc8fa-fbfb-11e5-95bb-fb10c59770a8.png)

The design is simple: there is a list of all the notes sorted by time to the left. Each note title is represented by the first line of the note. When you click on a note, its content shows up in the editor where you can create or modify notes. Saving happens automatically in the background and searching is as intuitive as it gets.
 
The design is all about getting out of the way of what truly matters - the content. The content is the heart of the program, it's the way of the people using it to express themselves. This should be reflected through from a beautifully simple user interface to the font choices, directly at making the overall experience of reading and writing delightful and enjoyable.

### Future Design

![](https://cloud.githubusercontent.com/assets/16375940/15803954/4463ca20-2b00-11e6-95d1-87e28212395f.png)
![](https://cloud.githubusercontent.com/assets/16375940/15803952/442c1012-2b00-11e6-8f5a-76b556182009.png)
![](https://cloud.githubusercontent.com/assets/16375940/15803953/444746ca-2b00-11e6-82b1-f4ce190d5027.png)

The pictures above are mockups of the future version of Notes (Showing the 3 different styles of writing).
Make sure you read [Future](https://github.com/nuttyartist/notes/wiki/Future) to understand the general idea of the future version of Notes. Here we'll discuss the specific features and design decisions.

You are welcome to contribute to the ideas (By editing this document and sending pull requests, and/or by discussing with us on Gitter: https://gitter.im/nuttyartist/notes) and to the design of the mockups in the mockups repo https://github.com/nuttyartist/notes-mockups.

Keep in mind that these and the ideas written here are just mockups and early drafts, so things may change.
Also, to grasp how these features interact we'll create a mockup video soon.

####So the future features and ideas:

1.**Folders**. Nested folders (folders inside folders) are a powerful way to manage and organize your notes, and we are doing it in a beautiful way (see the pictures above). Also inside the folders view will be **Trash** where you can easily restore your deleted notes and folders.

2.**Tags**. Tags are a great way to label notes under a certain name *across* folders. You can view all your tags in the folders view and you can see the current tags you gave to a note in the editor.

3.**Rich text with 3 styles**. We want people to experience writing at it's best. We think these 3 types of writing style 'Modern', 'Classic' and 'Manuscript' will meet most of people needs and that people will appreciate that we chose for them the best fonts, colors etc, so they could focus on just writing.

Yes, Notes is an opinionated app. It chooses your font, it chooses the colors and styles, so all you can do is write.
Any writer knows that the more things you can do instead of writing, the more tempted you will be to do those things instead of putting words on the page. We believe the approach we take is the true marvelous of engineering.

- When people will start typing the two of the sections at the top and bottom of the editor (where "+AW" and Modern (Sans)) will **fade away** leaving only the text. They will get restored each when hovering on each of them.
- When selecting text, a **bar will pop up** above the text with formatting options: **[bold, italic, link | big headline, small headline, quote | bullet list, ordered list]** and we may want to include also **[align left, align middle, align right]**.
- On every *new* and *empty* line there will be a little circle near the line where you could press it to add images, video, and a new 'part'.
(We will create a video mockup with all these and everything else)

4.The 'A' button (Which we may change to a different icon) will open a pop up with these options:
- Increase/decrease font size
- Toggle **Focus Mode**, which will let the user focus only on the current sentence and fade away other sentences (By Whitening/greying out their colors).
- Toggle **Typewriter Mode**, which will make the current text appear always and only in the middle (like a typewriter).
- Dark theme or Regular theme.

5.The **'W'** button will toggle **Writing Mode** which will just close the foldersView and the noteView in a click of a button to let the user focus instantly on writing. We might want to also let the option of the two sections in the editor fade away when writing only in this mode. But I'm not quite sure about it, maybe it's good for both of the situations.

6.The **'clock'** button will show you your note's history - it will open up a pop up with a draggable circle which we let you browse and see different versions of your note in different points of time and you could easily choose to restore a selected version.

7.The **'3 dots button'** will show these options:
- Sort notes by
- Find in note
- View -> Right to left , Always on top (Not quite sure about these).
- Publish
- Import/export data -> Import data, Export data

8.A **statics** button in the bottom right of the note editor. Clickin on it will pop up info about the note like characters, words, sentences, paragraphs and average reading time.

Other things:  
- 9.**Smart search.** We want notes to be a place for all or the absolute majority of people's stuff. And so, by having a lot of notes people need a good way to search through all of them. When searching notes should show "Top hit" with other top hits (if there are) and the rest should just be sorted like normally.  
- 10.**Pinned notes** for every folder (and for the All Notes folder) by right-clicking on a note and selecting "Pin note".  
- 11.Have the option to open notes in a separate window (that will show only the note itself) by double clicking on a note and right-clicking on it and selecting "Open in a new window".
- 12.Word 2013-lilke smooth cursor motion when writing.
- Collaboration.
- 13.Encryption.
- 14.Syncing.

Things not certain yet:
- Do the fonts in the mockups the best option for us? You may suggest. And we will need some typography expert opinion too.
- We know the fonts size will change automatically upon resizing the app, but in what way? How will we determine what size the fonts will be for each size of the app for each font?