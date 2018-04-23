Developer Log:

### 4/22/2018; Brevan
I have spent the last few hours pondering chunk loading techniques, both those for 1.8.9 and for later versions. We can effectively break down the loaders into two categories: connected and disconnected. Connected chunk loaders work by daisy chaining chunk loaders out from spawn chunks, and thus form continuous chains. Contrastingly, disconnected chunk loaders can be remote. I will evaluate a few chunk loaders I have found here, with pros and cons.

Connected
