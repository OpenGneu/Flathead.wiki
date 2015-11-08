# Exposing Instances of C++ Objects
There are many reasons to look into exposing objects - but mainly because you want to take a C++ instance and work with it on the JS side. 

Flathead allows you to expose instances to JS via the Object::New method, as follows: 

    MyObject *pMyInstance = new MyObject(); 
    Object *pJSInstance = Object::New("myInstance", pMyInstance);

This bit of code allows JS to have an instance of MyObject to pass around and back out to C++ in another spot if it so chooses. 

Adding further functionality, like function calls and access to the variables for it requires that you set its properties as such:

    pJSInstance->Set("isAmazing", false);
    pJSInstance->Set("HasAnAnswer", 42);
    pJSInstance->Set("CanBeTested", "Test string");
    pJSInstance->Set("CanHaveANumber", -42.00);

You can set all standard types using this functionality. They correspond to boolean, number and string types, from JS. Two further types are needed to be bound...

## Exposing Functions
To make the most use of the library I have to share a minor annoyance that C++ - **Member Function Pointers are nonsense and come with lots of compiler specific complication**. What this means is two fold: 
1. I wont be implementing them
2. They are insane to maintain across platforms. 

But that doesn't actually slow us down much.

We can utilize static methods or global c-like functions when we wish to provide the interface to our C++ instance. 

    protected:
        static int something;

    public: 
        static int MyObject::GetSomething(CallbackInfo &args)
        {
            return something;
        }

This is likely similar to the property getter/setter practices you are already used to, give or take. The method is expected to return the value you wish to have available on the JS side. 

This method is bound as follows: 

    pJSInstance->Set("GetSomething", &MyObject::GetSomething);

and it allows you to be able to call it as you would any other function in JS:

    (function () {
        "use strict";

        myInstance.GetSomething();
    })();

Passed into this static method was a CallbackInfo object reference. It provides a couple of options to you that can be used to provide access to member variables and functions - because what knows best about a type than a static method of that same type?

    protected:
        int somethingElse;

    public: 
        static int MyObject::GetSomethingElse(CallbackInfo &args)
        {
            MyObject *pObject = (MyObject *)args.data();

            return pObject->somethingElse;
        }

This static method knows about our object type, how to cast from its internal `void*` representation and knows how to get to its variables. This is the same mechanism used to expose other predefined types. When the methods are within the same class they can gain access to the internal/private methods and variables to make your lives more or less insane. 

You can read more about this on [StackOverflow - Class Methods](http://stackoverflow.com/questions/1485983/calling-c-class-methods-via-a-function-pointer).

### Global Functions
As you may expect, you can set global functions in the same way:

    Function *pJSFunction = Function::New("DoIt", &MyObject::DoIt);

Which is in turn exposed for JS as follows:

    (function () {
        "use strict";

        DoIt();
    })();

Notes: 
* All named objects and functions are created in the global context. 
* All exposed methods must be public and static. [SO](http://stackoverflow.com/questions/1485983/calling-c-class-methods-via-a-function-pointer)
* For more examples of how to use objects, you can refer to the Flathead Unit Tests [GH](https://github.com/OpenGneu/Flathead/blob/master/test/Flathead/Fixtures/Types/ObjectTests.cpp)
