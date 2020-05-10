# How to build a media bin

To build a functional media bin it is helpful to know what data needs to be included as well as the difference between standard cue settings vs specialized cue settings. Here's the constructor for the CueSpec object which is what we use to set the standard cue settings.
`

    def __init__(self, Cuetype = None, Title=None, Imagefile=None, Thumbnail=None, Cuelength = None, Starttime = None, Backgroundcolor = None, Layer = None , customTypePage = None):
        self.Cuetype = Cuetype          # default will be 'Media'
        self.Title = Title              # default is "Cue" + the comps digits
        self.Thumbnail = Thumbnail      # default is one of the sample images 
        self.Cuelength = Cuelength      # a generic time based on screen space 
        self.Starttime = Starttime      # will be the location where you released the mouse
        self.Backgroundcolor = Backgroundcolor      # default is blue
        self.Layer = Layer                      # the layer the mouse was released over
        self.CustomTypePage = customTypePage    # default is None, you can create custom cues here
`

Next we need to provide the data for the specialized cue data. Specialized cue data is the data specific to the type of cue you are building. In the case of a Media cue, you'd be passing Movie file data, and some others.
For detailed info on specialized cue types, see -
todo- build the Cue Specialization Page
