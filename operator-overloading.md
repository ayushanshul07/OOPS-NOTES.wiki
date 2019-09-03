string operator*(string& s1, int times){

}

***

to overload an arithmetic operator with sign? define a function named operator?

new and delete operator can also be overloaded. By overloading new and delete operator we can keep track of objects which are created on heap.
Both overloaded new and delete operator functions are static members by default. Therefore, they don’t have access to this pointer.


***


   void * operator new(size_t size)  
   {  
        cout<< "Overloading new operator with size: " << size << endl;  
        void * p = ::new student();  
        //void * p = malloc(size); will also work fine 
      
        return p; 
    } 
  
    void operator delete(void * p) 
    { 
        cout<< "Overloading delete operator " << endl; 
        free(p); 
    } 