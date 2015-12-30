# Introduction

If you've written a nice smxml statemachine description it's possible to display it as SVG graphic.
Details

Run in doc/graph_gen the script generate_svg.sh with smxml input file and see output generated in generated folder. You need graphviz/dot installed for this. The DotML transformator is included in the source.

See here output of mobile example:

![](http://s21.postimg.org/a9y9nipbb/mobile_smxml.png)

Currently it just displays all states and transitions. There's no difference between state types (CompoundState, HistoryState, DicisionState,...). 

# State Documentation

There're some specific state types in stateval. Syntax on this page is smxml.

## SimpleState
This state is used for all states which do not reference a view or include other states. So it's used also for initial and finish states at the moment.

## CompoundState
Could be parent of other states to group them together. This helps to create logical state groups.

## ViewState
Must reference a view. The definition of a view is defined by a specific viewmanager plugin. In most cases a view is a graphical screen which contains drawing elements and widgets. But for sure a view could contain what ever you like.

## DecisionState
Choose at runtime based on variable value which state transition should be walked to.

## HistoryState
A default transition points to the initial defined state transition. Depending on runtime transitions the target of this transition is redirected to last active state on the same hierarchy level. But pay attention as this is no deep history! A DeepHistoryState has to be implemented in future. 