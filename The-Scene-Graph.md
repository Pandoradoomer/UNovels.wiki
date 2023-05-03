# The Scene Graph

The scene graph, or scene structure is your main way of interacting with the scene. Within this window, you can add, remove, link scenes together and, most important of all, access what's inside.

Here's how a scene graph looks:

![Scene Graph Example](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Example.PNG)

# Using the Scene Graph

## Adding and Removing blocks

To **add** a block, simply right click on any empty spot inside the scene graph. You should see a little menu pop up:

![Scene Graph Context Menu](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Add_Block_Context_Menu.PNG)

Clicking that button will make a new story node appear:

![Scene Graph New Story Node](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Add_Block_Result.PNG)

To **delete** a block, right click on the node you want to delete. You should see another menu pop up:

![Scene Graph Delete Story Node](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Delete_Block_Menu.PNG)

Clicking the delete button will delete the story node.

(Note: the delete button is disabled on the Story Start node for obvious reasons; every story needs a start 😄)

## Linking blocks

To **link** a block, right click on the node you want to **start** the link from. Then, click the 'Link Block' option from the menu.

![Scene Graph Link](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Link_Block.PNG)

Next, find the node you want to link to in the graph and left-click it. 

![Scene Graph Linking In Progress](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Link_Block_In_Progress.PNG)

Now the two blocks are linked together.

![Scene Graph Link Done](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Link_Done.PNG)

If you want to remove a link from any block, go to the block you started the link from, right click it and press 'Remove Link'

![Scene Graph Link Remove](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Link_Done.PNG)

Now the scenes are lonely again...

## Editing Blocks

To edit a block you can either left-click it or right-click the block and press 'Edit Block'.

The result is that, the Inspector window on the right-hand-side of the screen will now show all the contents of your scene. Don't worry if you accidentally closed it, a new one will be opened as soon as you click on the block.

![Scene Graph Edit Block](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Edit_Block.PNG)

## Panning and Zooming

To pan around the scene graph window, hold your Control key (Command for Mac) and then drag your mouse across the screen.

![Scene Graph Pan Before](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Pan_Before.PNG)

![Scene Graph Pan After](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Pan_After.PNG)

To zoom, you can either use the mouse wheel, or the slider on the top left of the window. 

![Scene Graph Zoom Before](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Zoom_Before.png)

![Scene Graph Zoom After](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Zoom_After.png)

## The Buttons

The 'Save' button on the left does precisely what it says. It saves all the progress you've made. You should aim to click it periodically, as Unity has a tendency to be finicky, but don't worry too much about it. The scene graph also saves periodically, as well as whenever you exit it.

The 'Recentre View' button allows you to find your way back to where the story start is. If you've zoomed and panned enough that you lost track of the beginning of your graph, you can click 'Recentre View' and the graph will be centred on your 'Story Start' block.

![Scene Graph Recentre Before](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Recentre_Before.png)

![Scene Graph Recentre After](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Recentre_After.png)

The 'Rearrange Blocks' button also does what it says. It rearranges your blocks in a more organised way. How it does that, it tries to keep blocks that are linked close together, so that you don't have to do any untangling after the fact.

![Scene Graph Rearrange After](https://github.com/Pandoradoomer/UNovels/blob/main/WikiImages/SceneGraph_Rearrange.PNG)

