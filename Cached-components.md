# What

Catch components for whole hiearchy of the object.

### Rules
* Object has to be taken from this.transform.root.GetComponentInChildren
### Requirements
* Store type object into dictonary so it can be easily retrieved

# Why

If GetComponent() is used Unity has to look through objects and find the right component/object, which can take some time if done each frame. This solution should eliminate neccesary calls by storing type and component in dictonary which can be used to search for cached components.

# How

If component is not catched it calls GetComponent, otherwise it returns already stored document. In case it is not able to find requested component it throw error.