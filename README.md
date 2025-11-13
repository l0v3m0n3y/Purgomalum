# Purgomalum
api for purgomalum.com web service that filters and removes profanity and unwanted text from input
# Example
```cpp
#include "Purgomalum.h"
#include <iostream>

int main() {
    Purgomalum api;
    auto photos = api.censored_text("fuck this api").then([](json::value result) {
        std::cout << "Search results: " << result.serialize() << std::endl;
    });
    photos.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```
