# Tutorial On Tame Use


For those just starting out with _tame_, here is a brief tutorial.

## Example / Quick Tutorial

Here is a simple complete program written with _tame_ (code can be
found in the `sfslite` distribution under `tutorial/ex1.T` or via
anonymous CVS
[here](https://github.com/okws/sfslite/blob/master/tutorial/ex1.T)).  All of these examples assume that you have installed [sfslite](wiki/sfslite).  To enable building the tutorial files given below, configure sfslite with the `--enable-tutorial` flag to `configure`.

```cpp
#include "tame.h"
#include "parseopt.h"

tamed static void 
try_connect (str h, int port)
{
  tvars { int fd; }
  twait { tcpconnect (h, port, mkevent(fd)); }
  if (fd >= 0) {
    warn << "Connection succeeded!\n";
    exit (0);
  } else {
    warn << "Connection failed!\n";
    exit (1);
  }
}

int main (int argc, char *argv[])
{
  int port;
  if (argc != 3 || !convertint (argv[2], &port))
    fatal << "usage: ex2 <hostname> <port>\n";
  
  try_connect (argv[1], port);
  amain ();
}
```

If we put this code into the file `ex1.T`, then we can compile and run it as follows (of course, depending on where the SFS libraries are installed on your machine):

  % tame -o ex1.C ex1.T
  % g++ -I/usr/local/include/sfslite -g -Wall -Werror -Wno-unused  -c ex1.C
  % g++ -g -Wall -Werror -Wno-unused -o ex1 ex1.o -L/usr/local/lib/sfslite -lasync

Now you can run this little program to see if you can connect to various TCP ports around the internet:

  % ./ex1 www.yahoo.com 80
  Connection succeeded!
  % ./ex1 am.lcs.mit.edu 23
  Connection failed!

### Why is this Cool?

This is cool to a `libasync` developer because the function `try_connect` looks like a single function, even though it's calling `tcpconnect` and then waiting for a response.  Traditionally, another function would be explicitly required to accomplish the same task, as in the following example:


```cpp
static void try_connect_cb (int fd)
{
 if (fd >= 0) {
    warn << "Connection succeeded!\n";
    exit (0);
  } else {
    warn << "Connection failed!\n";
    exit (1);
  }
}

static void try_connect (str h, int port))
{
  // tcpconnect:
  //   Try to connect to host h, on port p; when the
  //   verdict is in, call the function try_connect_cb,
  //   with either the filedescriptor of the new socket,
  //   or <0 if the connection failed.
  tcpconnect (h, port, wrap (try_connect_cb));
}
```

Thus, the `tame` tool has spared the the programmer from having to call `wrap` (which prepares a closure and a continuation) and also from having to explicitly declare/define the callback `try_connect_cb`.  Though so doing in this example would not have been much of an inconvenience, one can imagine that real code in `libasnyc` can get very hairy, very quickly.

### Stepping Through the Code

First, note the additional include of the header `tame.h`, which is installed with [sfslite](/wiki/sfslite) in include directory:  

```cpp
#include "tame.h"
```

### TAME

Next, note the `tamed` keyword:

```cpp
tamed static 
void try_connect (str h, int port)
{
  ....
```

This syntax tells _tame_ that it should rewrite the function
`try_connect` to use tame-style closures and continuations.  In the
case of static functions, as we have here, _tame_ will first make a
static function declaration, then output its internal classes and
functions, and then output the function definition.  For non-static
functions (such as class methods), _tame_ will not output the
function declaration, and assumes the programmer has done so
manually. There is one wrinkle to manually writing function
declarations, which is that _tame_ automatically inserts a last
argument to functions that it rewrites, and manually-written function
declarations need to be consistent with this.  For instance, the above
code could equivalently be expressed as:

```cpp
static void try_connect (str h, int port, CLOSURE);
tamed void try_connect (str, int port)
{
  ....
```

The preprocessor macro `CLOSURE` expands to

```cpp
#define CLOSURE ptr<closure_t> __cls_g = NULL
```

The point is that the user gave the function `try_connect` with the
two arguments `'str h`' and `'int port.`' The _tame_ filter adds
the optional last argument, which it uses internally to make closures
within the function `try_connect`.  You can safely ignore this last
argument (`cls_g`), since your code will never reference it.

### `tvars`

Within a `tamed` function, the _tame_ filter looks for two types of blocks: `tvars{..}` and `twait{..}`, and also statements like `twait();` We discuss the first two here and the last later on in this document. The `tvars {...}` block is used to allocate stack variables. In this manner, _tame_ programming is like old-fashioned C programming: local variables should be declared all at the beginning of the function (or method) and then all occupy the same scope.  C++ has some neat scoping rules based on blocks within functions/methods, but _tame_ does not support them.

The code given is of the form:
```cpp
 tvars { int fd; }
```
Meaning that the programmer only wants one local stack variable, an integer whose name is 'fd.'  Simple enough.  

### twait { .. }  And mkevent(...)

The next type of block is the 'twait { ... }' block, which is used to make several parallel asynchronous functions and continuing on in the function only after all have completed:
```cpp
  twait { tcpconnect (host, port, mkevent(fd)); }
```
The idea is that all asynchronous calls within the `twait { ... }` block (such as `tcpconnect` in this case) are called, and when the last one returns, control will return to the next line after the `twait` block, with the exact same stack configuration. Of course there is other new syntax here.  Recall that in [[sfs:libasync]], one interface for connecting to a remote host via TCP is:
```cpp
tcpconnect_t *tcpconnect (str hostname, u_int16_t port, cbi cb,
                          bool dnssearch = true, str *namep = NULL);
```
Our code is using the first three arguments of `tcpconnect` and is ignoring the return value. The new syntax here is `mkevent(fd)`, which will tell _tame_ to generate a wrap of type `cbi`.  Recall that in libaysnc:
```cpp
typedef callback<void, int>::ref cbi;
```
That is, `cbi` is a callback, that should be called with one argument of type `int.` By convention, `tcpconnect` will call `cb` internally after it has completed its computation, with an integer representing its return value.  In general, say that we have variables `a,b,c` of types `A,B,C`, respectively.  Then, code of the form:

  mkevent(a,b,c)

Will compile to a callback of the form:
```cpp
  callback<void, A, B, C>::ref
```
That is, a callback that must be called with three variables, the first of type `A`, the second of type `B`, and the third of type `C`. To accomplish the generation of such a callback, _tame_ will first generate a function with a signature like:
```cpp
  void anonymous_callback_1 (A,B,C);
```
And _tame_ will then substitute `mkevent(a,b,c)` with `wrap (anonymous_callback_1)`.

Returning to our example, the syntax `mkevent(fd)` also tells tame that when `tcpconnect` finally returns via `'cbi cb`', to stick that integer result into the local variable `'int fd`' in the function `try_connect.` Under the hood, the logic of the auto-genreated callback is simply to load the parameters passed to it into the object that contains the tamed function's stack.  This gives the illusion of directly setting a stack variable without switching to a different function call (such as the callback).


## A Slightly More Involved Example

The next example [ex2.T](http://svn.okws.org/index.cgi/sfslite2/devel/1.1/tutorial/ex2.T?view=markup) is slightly more involved but does not require any new syntax or constructs.  It starts to get at the convenience that _tame_ can provide [[sfs:libasync]] programmers. Note that this example uses an RPC protocol ([ex_prot.x](http://cvs.pdos.csail.mit.edu/cvs/sfslite1/tutorial/ex_prot.x)), has a corresponding RPC server([exsrv.C](http://cvs.pdos.csail.mit.edu/cvs/sfslite1/tutorial/exsrv.C)), all of which can be found in the [sfslite](/wiki/sfslite) CVS distribution under `tutorial/`.

As a quick [[sfs:libasync]] refresher, the object involved with making asynchronous RPC calls is called an `aclnt.`  The most relevant method for the `aclnt` object is the `aclnt::call` function, whose signature for our purposes is:
```cpp
callbase *call (u_int32_t procno, const void *in, void *out, aclnt_cb);
```
Note there are optional arguments that have been omitted for clarity.  The first argument to `call()` is the RPC procedure number that will be called, which is often represented by an enumerated value in C/C++ code.  The next two arguments to `call()` tell it where to find the argument to the RPC call, and where it should put the response when the RPC completes.  Note that the `out` argument needs to be dynamically allocated and persist past the scope of the caller, since it will be set arbitrarily long in the future (accounting for network delay and so on). The final argument is the callback to call once the RPC completes. `aclnt_cb` is given by:
<code>
typedef callback<void, clnt_stat>::ref aclnt_cb;
```
The `clnt_stat` type is the standard RPC enumerated type for reporting the status code of an RPC call. Thus, `aclnt_cb` is a callback that expects to be called with one argument, of type `clnt_stat`, that will report how the RPC fared --- did it succeed, did it timeout, was it rejected due to a protocol mismatch, etc.

The code below makes several RPCs in a parallel; this idiom is common in asynchronous network code.

```cpp
#include "tame.h"
#include "parseopt.h"
#include "ex_prot.h"
 
tamed static void 
try_rpc (str h, int port, cbb cb)
{
  tvars {
    bool ret (false);
    int fd, r1;

    // standard libasync class that wraps a TCP connection
    ptr<axprt_stream> x;

    // standard libasync class for an anonymous RPC client
    ptr<aclnt> cli;

    // the ex_* datatypes were generated from the input 
    // protocol file ex_prot.x, for demostration purposes.
    // 
    //   ex_str_t - an RPC string
    //   ext_struct_t - a simple RPC struct, with two fields
    //     of type ex_str_t and unsigned.
    //
    ex_str_t r2, a2;
    ex_struct_t r3;

    // standard RPC return codes, that will be set when our
    // RPCs complete.
    clnt_stat e1, e2, e3;
  }

  twait { tcpconnect (h, port, mkevent (fd)); }
  if (fd < 0) {
    warn ("%s:%d: connection failed: %m\n", h.cstr(), port);
  } else {

    // great, we have a working TCP connection; now, simply 
    // wrap it in a libasync object, so we can send and 
    // receive RPCs over it
    x = axprt_stream::alloc (fd);

    // Given the TCP connection x, make an RPC client that 
    // will speak the protocol declared in the file ex_prot.x
    cli = aclnt::alloc (x, ex_prog_1);

    // load in values into RPC arguments
    a2 = "go hang a salami i'm a lasagna hog";
    
    twait {
      //
      //   EX_RANDOM, EX_REVERSE and EX_STRUCT are RPC procedure
      //   numbers, defined automatically by the RPC compiler.
      //
      cli->call (EX_RANDOM, NULL, &r1, mkevent(e1));
      cli->call (EX_REVERSE, &a2, &r2, mkevent(e2));
      cli->call (EX_STRUCT, NULL, &r3, mkevent(e3));
    }
    if (e1 || e2 || e3) {
      warn << "at least 1 RPC failed!\n";
    } else {
      warn << "the results are in:\n"
	   << "\trandom # = " << r1 << "\n"
	   << "\treversed string = " << r2 << "\n"
	   << "\tstuct = { s = " << r3.s << "; u = " << r3.u << " }\n";
      ret = true;
    }
  }
  (*cb)(ret);
}

static void finish (bool rc)
{
  exit (rc ? 0 : -1);
}

int main (int argc, char *argv[])
{
  int port;
  if (argc != 3 || !convertint (argv[2], &port))
    fatal << "usage: ex2 <hostname> <port>\n";
  
  try_rpc (argv[1], port, wrap (finish));
  amain ();
}
```

The thing to note here is that after `tcpconnect` returns successfully via the `twait` mechanism discussed above, a volley of 3 RPCS are launched in parallel.  When the last RPC returns, control picks up right after the corresponding `twait` block.  Also, the new function `try_rpc` does not call exit directly; rather, it `returns` to the caller via the continuation `cbb cb` passed into the function.  

## An Example With a Loop
A major complaint about event programming is that it destroys intuitive
control flow constructs, such as `while` loops.  The next example
([ex3.T](http://svn.okws.org/index.cgi/sfslite2/devel/1.1/tutorial/ex3.T?view=markup)) shows how _tame_ helps programmers keep their loops:

```cpp
#include "tame.h"
#include "parseopt.h"
#include "ex_prot.h"
 
tamed static void 
try_rpc (str h, int port, cbb cb)
{
  tvars {
    bool ret (false);
    int fd, n (5), i;
    ptr<axprt_stream> x;
    ptr<aclnt> cli;
    vec<int> rv;
    vec<clnt_stat> status_codes;
  }
  
  twait { tcpconnect (h, port, mkevent(fd)); }

  if (fd < 0) {
    warn ("%s:%d: connection failed: %m\n", h.cstr(), port);
  } else {
    x = axprt_stream::alloc (fd);
    cli = aclnt::alloc (x, ex2_prog_1);

    status_codes.setsize (n);
    rv.setsize (n);

    twait {
      for (i = 0; i < n; i++) {
        cli->call (EX_RANDOM, NULL, &rv[i], mkevent(status_codes[i]) );
      }
    }
    ret = true;
    // check for n-fold success as usual
    for (i = 0 ; i < n; i++) {
      if (status_codes[i]) {
        warn << "A failure: " << status_codes[i] << "\n";
        ret = false;
      } else {
         warn << "Result " << i << ": " << status_codes[i] << "\n";
      }
    }
  }
  (*cb) (ret);
}

static void finish (bool rc)
{
  exit (rc ? 0 : -1);
}

int main (int argc, char *argv[])
{
  int port;
  if (argc != 3 || !convertint (argv[2], &port))
    fatal << "usage: ex2 <hostname> <port>\n";
  
  try_rpc (argv[1], port, wrap (finish));
  amain ();
}
```

This example is slighlty more involved than the previous example because the results from the RPC calls must be put into different vector slots.  However, the _tame_ syntax remains the same.  

A really cool result of tame is that parallel constructs (like the one above) are very similar syntactically to serial constructs.  Recalls that the core of the above example was the following code, which launches a volley of RPCS in parallel:
```cpp
twait {
  for (i = 0; i < n; i++) {
    cli->call (EX_RANDOM, NULL, &rv[i], mkevent(status_codes[i]) );
  }
}
```
Let's say that for whatever reason, we now wanted this code to execute in serial: one RPC launches only after the previous finishes. Then, all we have to do is swith the order of the `twait` and `for` lines!
```cpp
for (i = 0; i < n; i++) {
  twait {
    cli->call (EX_RANDOM, NULL, &rv[i], mkevent(status_codes[i]) );
  }
}
```

## Feature List / More Examples

#### Generating a callback with 2 or more free variables

```cpp
void my_existing_function (int i callback<void, ptr<int>, bool>::ref cb)
{
  (*cb) (New refcounted<int> (i+2), false);
}

tamed void foo_func ()
{
  tvars {
    ptr<int> ip;
    bool b;
  }

  twait { my_existing_function (1, mkevnt(ip, b)); }
}
```

#### Using Classes

Using classes, and setting class members with 'mkevent(..)' is exactly the same as dealing with stack variables:

```cpp
static void 
my_existing_function2 (int i, callback<void, ptr<int> >::ref cb)
{
  (*cb) (New refcounted<int> (i+4));
}

class my_class_t {
public:
  void my_method (int i, CLOSURE);
private:
  ptr<int> k;
};

tamed void my_class_t::my_method (int i)
{
  tvars { ptr<int> j; }
  twait {
    my_existing_function2 (i, mkevent(j)); /* exactly as before */
    my_existing_function2 (i, mkevent(k)); 
  }
}
```

In this example, we are making two calls to the same asynchronous function, `my_existing_function2`.  In the first case, we ask for the callback to put its result into the stack variable `j`.  In the second case, we ask for the callback to put its result into `this->k`.  Note that _tame_ will work with private members.

## Advanced Usage and Control Flow

The `twait{..}` mechanism just discussed should be sufficient for a large percentage of control flow in asynchronous networked applications.  It provides an intuitive decomposition of a program into parallel and serial components.  The parallel components are dispatched from within a `twait{...}` block.  Each component dispatched is a serial component, which may, in turn, contain parallel components.  In other words, functions that return via continuation-passing style are the serial components in this model.  To make a new unit of serialized computation, one need declare a new function (or class method).  Such a program decomposition seems consistent with intuition.  By contrast, in manual event-driven programming, functions lose their intuitive correspondence to a program's design, since separate functions are often need to embody "the second half of a computation, after the blocking call."

Though the `twait {...}` style of programming is simple and sufficient for many applications, other situations demand more complicated control flow, which _tame_ can accommodate:

### RPC Windowing

When programming Web applications, or other distributed systems, I often find myself "RPC Windowing."  That is, I have 1,000 RPCs to make but want to be polite and not blast them all at once.  So the obvious solution is to set a window (like 5) and commit to having at most that many RPCs outstanding at a given time.

At first I thought this sort of thing was possible just given the primitives already described, but there is a deep problem.  In RPC windowing, when each RPC returns to the caller, a new RPC must be launched.  However, with `twait{...}` as decribed above, control only returns after _all_ RPCs have returned.

To accomplish tasks with more involved control flow (such as RPC Windowing) a more expressive mechanism is required, given by the nonblocking calls `twait {...}` statement in _tame_. As we will see later, `twait {...}` block is easily implemented in terms of the `twait();` statement.


Here is a sample program
([ex4.T](http://svn.okws.org/index.cgi/sfslite2/devel/1.1/tutorial/ex4.T?view=markup)):

```cpp
#include "tame.h"
#include "arpc.h"
#include "parseopt.h"
#include "ex_prot.h"

tamed static void 
dostuff (const str &h, int port, cbb cb)
{
  // declare all of your "stack" variables here
  tvars {
    int fd (99999);
    ptr<axprt_stream> x;
    ptr<aclnt> cli;
    vec<int> res;
    vec<clnt_stat> errs;
    int ntot (40), window_sz (5), id;
    int nsent (0), nrecv (0);
    bool err (false);
    rendezvous_t<int> rv;
    bool ret (true);
    int return_id;
  }

  // Call tcpconnect, and block until it returns; when it does return,
  // assign the local variable 'fd' to the result.
  twait { tcpconnect (h, port, mkevent(fd)); }

  if (fd < 0) {
    warn ("%s:%d: connection failed: %m\n", h.cstr(), port);
    err = true;
  } else {
    res.setsize (ntot);
    errs.setsize (ntot);
    x = axprt_stream::alloc (fd);
    cli = aclnt::alloc (x, ex_prog_1);

    // Now do the pipelined/windowed RPCs
    while (nrecv < ntot) {
      if (nsent < ntot && nsent - nrecv < window_sz) {
	// Launch new calls since there is room in the window!
	cli->call (EX_RANDOM, NULL, &res[nsent], 
		   mkevent (rv, nsent, errs[nsent])); 
	nsent++;
      } else {
	// Harvest
	twait (rv, id);
	if (errs[id]) {
	  err = true;
	  warn << "RPC error: " << errs[id] << "\n";
	} else {
	  warn << "Success " << id << ": " << res[id] << "\n";
	}
	nrecv++;
      }
    }
    warn << "All done...\n";
  }
  (*cb) (!err);
}

static void finish (bool rc)
{
  exit (rc ? 0 : -1);
}

int
main (int argc, char *argv[])
{
  int port;
  if (argc != 3 || !convertint (argv[2], &port))
    fatal << "usage: ex2 <hostname> <port>\n";
  
  dostuff (argv[1], port, wrap (finish));
  amain ();
}
```

The details of establishing an RPC-over-TCP connection are exactly as before.  The difference comes with how the asynchronous calls are fired off, and later joined. 

```cpp
cli->call (EX_RANDOM, NULL, &res[nsent], 
                    mkevent (rv, nsent, errs[nsent]));
```

Asynchronous calls launched outside of `twait {...}` block are first associated with a pointer to a `rendezvous.` A `rendezvous_t` is a simple object that will coordinate launches and joins for a given group of events (see `libtame/tame_core.h` for the class definition of a `rendezvous_t`). Each `rendezvous_t` is also associated with data types used in distinguishing callbacks from each other when they are eventually joined.  In the given case, we are launching `window_sz` RPCs, labelled by an integer from 0 to _window_sz - 1_. A distinct value for `i` is associated with each call, and consequently, with each callback.

As before, the callback argument is given with `mkevent(..)` syntax, but with an extra arguments, to express the rendezvous the new callback belongs to, and also any bound-int values.  When this function eventually "returns" by calling its callback, it will set the status of the RPC to the _i_th slot of the vector `errs.`

Once all RPCs in the windows are launched, control will continue to the subsequent `twait` statement:

```cpp
   while (nrecv < ntot) {
      if (nsent < ntot && nsent - nrecv < window_sz) {
         // Launch new calls since there is room in the window!
         cli->call (EX_RANDOM, NULL, &res[nsent], 
                    mkevent (rv, nsent, errs[nsent])); 
         nsent++;
      } else {
         // Harvest
         twait (rv, id);
         if (errs[id]) {
           err = true;
           warn << "RPC error: " << errs[id] << "\n";
         } else {
           warn << "Success " << id << ": " << res[id] << "\n"
         }
         nrecv++;
       }
    }
```
The condition in the `while` loops returns true so long as there are calls that remain to be received. Thus, assuming that `window_sz` and `ntot` are greater than 0, control will reach the `twait();` statement at least once. As the comments suggest, control will appear to block at the `twait` statement until one of the RPC calls from above completes. When control passes the `twait();` statement, the closure variable `id` will be set with the values bounds to the joined asynchronous call at call time.  If the call launched when `i==2` above, then `id` will have the value 2.  In this way, code after the `twait();` statement can respond to the specific RPC that returned.

In the above example, the declaration of the `rendezvous_t` and all references to it are in the same function, but keeping all references to a `rendezvous_t` within a single function is not required.  New callbacks can be added to rendezvous and can be subtracted via `twait` from anywhere where the given rendezvous is in scope.  Of course, `rendezvous_t`s are regular C++ objects, so they can be passed to functions, declared `extern`, etc.

It is suggested that all coordination variables created with `mkevent` calls are later `twait`ed on, and I have trouble thinking of a case in which one would not want to `twait` on all outstanding calls.  However, programs should still work as expected if zombie calls are leftover.  That is, the `rendezvous` will only be deallocated once all of its callbacks have been called.

### Fastest Connection First

Another example that comes to mind is to make a equivalent request of _N_ replicas, and to continue the computation only with the first to respond.  Such a policy is easily implemented with `twait`: 

```cpp
tamed static 
void connect (vec<str> hosts, int port, cbi done)
{
  VARS {
    u_int i;
    ptr<int> fd;
    rendezvous_t<u_int, ptr<int> > rv;
    bool got_one (false);
  }

  for (i = 0; i < hosts.size (); i++) {
    fd = New refcounted<int>();
    tcpconnect (hosts[i], port, mkevent (rv,i,fd, *fd));
  }
  
  while (rv.n_triggers_left ()) {
    twait(rv, i, fd);
    warn << hosts[i]  << ":" << port << ": ";
    if (*fd >= 0) {
      warnx << "connection succeeded";
      if (!got_one) {
	(*done) (*fd);
	got_one = true;
      } else {
	warnx << "... but too late!";
	close (*fd);
      }
      warnx << "\n";
    } else {
      warnx << "connection failed\n";
    }
  }
  if (!got_one)
    (*done) (-1);
}
```

This code is part of a larger example
([ex7.T](http://cvs.pdos.lcs.mit.edu/cvs/sfslite1/tutorial/ex7.T?view=markup)) that given _N_ different hostnames, does parallel DNS lookup and TCP session establishments.  Whichever host is ready to go first is kept, and the others are closed.  Then, a Web request is issued, read, and dumped to standard output.

### Implementing twait{} with twait();

In my short experience using _tame_, I've done most of my work with the more straightforward `twait {...}` construct, and I think that most people will have the same experience.  For this reason, _tame_ implements `twait {...}` as a primitive, and not in terms of more expressive `twait();` construct.  The real advantage to `twait {..}` as a primitive is that the code that _tame_ emits is much simpler for `twait{..}`, and therefore, programmers will find this code easier to debug.

However, as an exercise, one is easily implemented in terms of the other.  The following input code:

```cpp
twait {
   /* blocking code */
}
/* code after the block */
```

Is equivalent to:
```cpp
twait {
  rendezvous_t<> __fresh_rv;
}

/* blocking code, in which all callbacks mkevent(a,b,c) are
 * rewritten as mkevent(__fresh_rv,a,b,c)
 */

while (__fresh_rv.n_triggers_left ()) {
  twait (__fresh_rv);
}
/* code after the block */
```

An example to test this is
[ex3b](http://cvs.pdos.lcs.mit.edu/cvs/sfslite1/tutorial/ex3b.T?view=markup),
which does the same this as
[ex3](http://cvs.pdos.lcs.mit.edu/cvs/sfslite1/tutorial/ex3.T?view=markup) but with non-blocking flow instead of `twait`.
