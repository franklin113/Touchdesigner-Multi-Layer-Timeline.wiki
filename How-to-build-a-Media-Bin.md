# How to build a media bin

To build a functional media bin it is helpful to know what data needs to be included. Here's the constructor fo the CueSpec object which is what we use to build cues.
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