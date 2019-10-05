# Node

Definition:

``` c#
public abstract class Node
```

Name space: `UIEngine`

It is the base class for all nodes such as [`ObjectNode`]() and [`MethodNode`](). 

It has the following members:

---

## Name

It stores the name of a specific node. Usually, the name should be the same as the original property name in object model. 

The name is used as a unique identifier for an object, so **do not use duplicate name**. 

Its value is loaded from the [Visible]() attribute attached to the target object. 

> Note: Name can be different from [Header]()

### Definition

``` c#
	public string Name { get; set; }
```

---

## Parent

It stores the reference to its parent. 

This property is for keeping tracking its parent object node, and therefore maintains object tree. 

### Definition:

``` c#
public ObjectNode Parent { get; internal set; }
```

### Setter

> Note: it is not accessible to external code

---

## Description

It stores the description of this object node. 

Its value is loaded from the [Visible]() attribute attached to the target object. 

### Definition

``` c#
public string Description { get; set; }
```

---

## Preview

It stores the information about the preview of this object node. 

Preview is updated by the [`PreviewExpression`](#Preview Expression) delegate. 

> Note: it is an abstract and protected property

### Field

The default value is `...`, which shows up when the preview or object data have not been fully loaded. 

> Note: it is a protected field

### Definition

``` c#
protected abstract string Preview { get; set; }
```

---

## Preview Expression

It is a delegate which defines the way that the object data should be interpreted as a preview. 

### Definition

``` c#
public Func<object, string> PreviewExpression { get; protected set; }
```

### Default Value

The default behavior of preview expression is to invoke `.ToString()` on the object. 

It is free to change to a better way, but `PreviewExpression` should not be subscribed to multiple delegates, since it should only be used like a function pointer. 

### Function Signature

#### Parameter

It has only one parameter, which is the `object` type. It should be assumed to be the object data of this object node. 

#### Return Value

The string representation of the object. 

### Setter

> Note: it is a protected method