
# MessagePack

[MessagePack](http://msgpack.org) is an efficient binary serialization format.

# MessagePack-Ruby

This is a fork of [Ruby MessagePack library](https://github.com/msgpack/msgpack-ruby).

It aims to add the support for extended types from the MessagePack specification to the MessagePack-Ruby library.

# Extended Types

## Use cases

* Create serializers and deserializers for types not explicitly supported by the MessagePack specification, like Time or Symbol. 
* Create SerDes mechanism for user-defined classes.

## Serializing to Extended Types

### Low-level serialization
By default, when a `MessagePack::Packer` instance is requested to pack an object of an unknown class, it will delegate the packing to the object's `to_msgpack` method. 

To be packable, the object needs to respond to the `to_msgpack` method. 

For example: 

    class MyClass
      def initialize( data )
          @data = data.to_s
      end 
      def to_msgpack( packer )
          MessagePack::ExtType.pack( packer, 22, @data )
      end 
    end

will use extended type number 22 for packing instances of MyClass class.
In this particular case, the extended type data (payload) will be whatever is supplied to the initializer of MyClass. 

`MessagePack::ExtType.pack` hides the low level details of the `MessagePack::Packer` and `MessagePack::Buffer` from the user. 

It is possible to use `Packer#write_extended_header` and `Buffer#write` directly to achieve the same effect as `ExtType.pack`. However, this requires slightly more caution because it may result in an incorrect output if the length argument supplied to `Packer#write_extended_header` does not match the actual byte length of the string fed to `Buffer#write`.

### High-level serialization

The default low-level `to_msgpack` mechanism gives the control of the extended type number **to the packed object**, not to the packer. 

If the opposite is desired, it is possible to register classes with a packer and this way give the control of the extended type number **to the packer**. In that case, the object's serialization method only needs to return the payload as a string, everything else is handled by the packer. For that reason, this approach is called "high-level" packing.

When a class is registered with a packer, the method called on that class instances is `to_exttype`: 

    class MyClass  # (reusing the initializer from above)
      def to_exttype( typenr, packer )
        return @data
      end
    end
    packer = MessagePack::Packer.new
    packer.register_exttype 33, MyClass

### Handling unregistered classes

By default, registered classes will be handled by the described high-level mechanism, and for unregistered classes the packer will fall back to the low-level `to_msgpack` mechanism. 

To prevent the packer from falling back to `to_msgpack` in case of unregistered classes, the packer can be created with the `:unknown_class => false` option: 

    packer = MessagePack::Packer.new :unknown_class => false

A packer created this way will refuse objects of unregistered classes and raise TypeError when such objects are to be packed. 


### Low-level packing of registered classes

If some classes need to be handled by a packer via the low-level mechanism, but 
- the packer is set up to refuse unknown classes, and/or 
- a method different from `to_msgpack` should be used,

the class can be registered with the packer using `nil` _typenr_: 

    packer.register_exttype nil, MyClass

Finally, instead of predefined methods on the registered class, it is possible to register any callable object as the handler of the registered class: 

    packer.register_extended(Time, 0x7f) do |typenr, time, packer|
      [time.to_i].pack("l>")
    end

Or, if a low-level packing is desired: 
    
    packer.register_extended(Time, nil) do |time, packer|
      MessagePack::ExtType.pack( packer, 0x7f, [time.to_i].pack("l>") )
    end

which is equivalent to the even lower-level code: 
    
    packer.register_extended(Time, nil) do |time, packer|
      buff= packer.buffer
      buff.write_extended_header(0x7f, 4)
      buffer.write_uint32(time.to_i)
    end

## Deserializing objects

Use *MessagePack.unpack*:

    require 'msgpack'
    obj = MessagePack.unpack(msg)

