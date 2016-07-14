# template_array in C
## Methods
* ### **push_back**

    Definition:
    ``` C
    void push_back(Array(T) self, T value)
    ```
    Subscription:
    Puts new element `value` at the end of array. If size equals to capacity, memory reallocates by using method `reserve`. Size increses by one.

* ### **pop_back**

    Definition:
    ``` C
    T pop_back(Array(T) self) throws_(EMPTY_ARRAY)
    ```

* ### **reserve**

    Definition:
    ``` C
    void reserve(Array(T) self)
    ```

* ### **shrink**

    Definition:
    ``` C
    void reserve(Array(T) self)
    ```

* ### **is_empty**

    Definition:
    ``` C
    _Bool is_empty(Array(T) self)
    ```

* ### **has_index**

    Definition:
    ``` C
    _Bool has_index(Array(T) self, int index)
    ```

* ### **at**

    Definition:
    ``` C
    T at(Array(T) self, int index) throws_(INDEX_IS_OUT_OF_RANGE)
    ```

* ### **set**

    Definition:
    ``` C
    void set(Array(T) self, int index, T value) throws_(INDEX_IS_OUT_OF_RANGE)
    ```

* ### **insert**

    Definition:
    ``` C
    void insert(Array(T) self, int index T value) throws_(INDEX_IS_OUT_OF_RANGE)
    ```

* ### **pop**

    Definition:
    ``` C
    T pop(Array(T) self, int index) throws_(INDEX_IS_OUT_OF_RANGE)
    ```

* ### **clear**

    Definition:
    ``` C
    void clear(Array(T) self)
    ```

* ### **copy**

    Definition:
    ``` C
    Array(T) copy(Array(T) self)
    ```

* ### **swap**

    Definition:
    ``` C
    void swap(Array(T) self, int index_1, int index_2) throws_(INDEX_IS_OUT_OF_RANGE)
    ```