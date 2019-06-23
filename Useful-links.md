

#### Testing if an arbitrary pointer is a valid Objective-C object
https://blog.timac.org/2016/1124-testing-if-an-arbitrary-pointer-is-a-valid-objective-c-object/

#### Tagged Pointer Strings
https://www.mikeash.com/pyblog/friday-qa-2015-07-31-tagged-pointer-strings.html

#### Tagged pointer
https://en.wikipedia.org/wiki/Tagged_pointer
> A significant example of the use of tagged pointers is the Objective-C runtime on iOS 7 on ARM64, notably used on the iPhone 5S. In iOS 7, virtual addresses are 33 bits (byte-aligned), so word-aligned addresses only use 30 bits, leaving 3 bits for tags. Objective-C class pointers are word-aligned, and the tag fields are used for many purposes, such as storing a reference count and whether the object has a destructor.[2][3]

#### Non-pointer isa 
http://www.sealiesoftware.com/blog/archive/2013/09/24/objc_explain_Non-pointer_isa.html

#### ObjC NSNumbers returned as NSTaggedPointerString
https://forums.couchbase.com/t/objc-nsnumbers-returned-as-nstaggedpointerstring/10707

#### OBJC_DISABLE_TAGGED_POINTERS
https://translate.google.com/translate?depth=1&rurl=translate.google.com&sl=zh-CN&sp=nmt4&tl=en&u=https://github.com/wangwayhome/TaggedPointer

On iOS 12 `OBJC_DISABLE_TAGGED_POINTERS=YES` cause crash with message in console: `objc: tagged pointers are disabled`:
```
#5	0x0000000104b8c1fc in _objc_registerTaggedPointerClass ()
#6	0x0000000107ad482d in _libxpc_initializer ()
#7	0x00000001054b4a7d in libSystem_initializer ()
```