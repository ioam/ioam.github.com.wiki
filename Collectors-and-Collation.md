

* Using the new .hvz format means we can deprecate/remove ViewFile from lancet.

* Idea of a FileReference which could be a new Element type that shows the object repr (from the metadata), the entry (need to make entry part of the general API, even if unsupported sometimes) and the filename (basename only). As a reference, it becomes an actual object by calling the ``resolve`` method.