We have a system for filling in the cue's "Specialized" page with custom parameters from external tox. The CueSpec class has a member called CustomTypePage.  If you pass in a page object from your tox into this within your drop script, your parameters will show up in the Specialized page.

`

class CueSpec:

    def __init__(self, Cuetype = None, Title=None, Thumbnail=None, Cuelength = None, Starttime = None, Backgroundcolorr = None, Backgroundcolorg = None, Backgroundcolorb = None, Layer = None , customTypePage = None):
        self.Cuetype = Cuetype
        self.Title = Title
        self.Thumbnail = Thumbnail
        self.Cuelength = Cuelength
        self.Starttime = Starttime
        self.Backgroundcolorr = Backgroundcolorr
        self.Backgroundcolorg = Backgroundcolorg
        self.Backgroundcolorb = Backgroundcolorb
        self.Layer = Layer
        self.CustomTypePage = customTypePage