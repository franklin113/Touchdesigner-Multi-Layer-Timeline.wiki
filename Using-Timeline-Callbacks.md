TD-MTL has a fairly simple callback system once you see how it works. The "Time" component that handles all timing passes callback information to the "Facade" class which then forwards these to the right place. 

## How to receive and interact with this callback data?
Found here, /Program/Interface/Multi_Layer_Timeline/Timeline3D/Playback, we have a simple base and derived class structure that makes the process quite straightforward. 

### Each cue type has it's own callback class
![image](https://user-images.githubusercontent.com/22523703/81624460-3927bc80-93c4-11ea-808f-db011a40673d.png)

### If you are only using a certain type of cue, don't worry about the other ones, they do nothing by default. (as of the time of writing this)

# How do I trigger an event?

### Override the derived class' methods. A "Start" callback will probably end up meaning something entirely different for every user so how would we define this for you?
![image](https://user-images.githubusercontent.com/22523703/81624597-958adc00-93c4-11ea-88b1-ed21a71f430e.png)
An example derived class, Osc Type Cue.