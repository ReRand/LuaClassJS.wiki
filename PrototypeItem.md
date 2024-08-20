<table>
<tr><td>

a fake item in a class using JavaScript's Objects<br>
<table>

<tr><td> Lua </td></tr>
<tr><td>

```lua
local class, new = require("classjs")("class", "new");


local Example = class "Example" {
    Type = 1
};


local ex = new "Example"();


print(ex.Type == 1) -- true
print(ex.Type == 2) -- false

print(ex.Type.__writable) -- true
```

</td></tr>
</table>

</td><td> 

`Metatable`

</td><td>

- [classjs / lib / classes / PrototypeItem](https://github.com/ReRand/LuaClassJS/tree/master/classjs/lib/classes/PrototypeItem)
- [classjs / lib / classes / Object](https://github.com/ReRand/LuaClassJS/tree/master/classjs/lib/classes/Object)

</td></tr>

</table>

<table>
<tr>

<td>

#### Arguments:
> - [*parent*](https://github.com/ReRand/LuaClassJS/wiki/PrototypeItem.__parent) `class`<br>
> parent class instance<br>
>
> - [*value*](https://github.com/ReRand/LuaClassJS/wiki/PrototypeItem.__value) `Any`<br>
> value of the item<br>
>
> - *?descriptors* `Table`<br>
> descriptors like [*writable*](https://github.com/ReRand/LuaClassJS/wiki/PrototypeItem.__writable), [*configurable*](https://github.com/ReRand/LuaClassJS/wiki/PrototypeItem.__configurable), and [*enumerable*](https://github.com/ReRand/LuaClassJS/wiki/PrototypeItem.__enumerable)
> <br>

<br>

</td><td>

#### Methods
> - <b> [🛈](https://github.com/ReRand/LuaClassJs/wiki/Prototype.new()) new() </b>
> - <b> [🛈](https://github.com/ReRand/LuaClassJs/wiki/Prototype.__isa()) __isa() </b>
> - <b> [🛈](https://github.com/ReRand/LuaClassJs/wiki/Prototype.__super()) __super() </b>

---

#### Properties
> - <b> [🛈](https://github.com/ReRand/LuaClassJs/wiki/Prototype.__name) __name </b>
> - <b> [🛈](https://github.com/ReRand/LuaClassJs/wiki/Prototype.__instances) __instances </b>
> - <b> [🛈](https://github.com/ReRand/LuaClassJs/wiki/Prototype.__prototype) __prototype </b>
<br>

</td>

</table>

<br> <h1> [🢀 Back](https://github.com/ReRand/LuaClassJS/wiki) </h1>