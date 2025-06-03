# Jthread

Class `dp::jthread` represents a thread with an associated stop state which will, if joinable, request a stop and join on its own destruction. It follows the same interface as `std::jthread` which itself largely follows that of `std::thread`. When constructing a jthread, if the callable used is invocable with a stop token as its first parameter, and if that stop token is not provided as an argument, the jthread will implicitly pass its own stop token to the callable. If not, the jthread will maintain a stop state which is not associated with the callable it is executing.

## Interface

|                                                                                                      |                                                                                                                                             |
|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| [`joinable`](https://en.cppreference.com/w/cpp/thread/jthread/joinable.html)                         | Returns whether the underlying thread is joinable.                                                                                          |
| [`get_id`](https://en.cppreference.com/w/cpp/thread/jthread/get_id.html)                             | Returns the id associated with the thread.                                                                                                  |
| [`hardware_concurrency`](https://en.cppreference.com/w/cpp/thread/jthread/hardware_concurrency.html) | Returns the number of hardware threads supported by the current implementation.                                                             |
| [`join`](https://en.cppreference.com/w/cpp/thread/jthread/join.html)                                 | Blocks the current thread until the `jthread`'s thread finishes execution.<br>NB: Calling `join()` does not issue a stop request.           |
| [`detach`](https://en.cppreference.com/w/cpp/thread/jthread/detach.html)                             | Detaches the underlying thread from the `jthread` object, to run independently.<br>NB: Also clears the `jthread` object's owned stop state. |
| [`swap`](https://en.cppreference.com/w/cpp/thread/jthread/swap.html)                                 | Swaps two `jthread` instances. Does not throw. Both a member and free function are provided.                                                |
| [`get_stop_source`](https://en.cppreference.com/w/cpp/thread/jthread/get_stop_source.html)           | Returns a `dp::stop_source` associated with the stop state of the object.                                                                   |
| [`get_stop_token`](https://en.cppreference.com/w/cpp/thread/jthread/get_stop_token.html)             | Returns a `dp::stop_token` associated with the stop state of the object.                                                                    |
| [`request_stop`](https://en.cppreference.com/w/cpp/thread/jthread/request_stop.html)                 | Issues a stop request via the underlying stop state of the object.                                                                          |

## Sample code

```cpp

int main(){

    //No stop token provided => uses the jthread's own internal stop state
    dp::jthread my_thread{[](dp::stop_token tok){
        while(!tok.stop_requested()){
            do_some_thing();
        }
     }};

    //...

} //Here the destruction of my_thread implicitly issues a stop request and joins
```