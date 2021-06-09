# Multi-Dimensional Indices
Hypercomm supports mapping vils over multiple dimensions; it treats specializations of `std::tuple` as _n_-dimensional, where _n_ is the tuple's size. In the following demo program, `locality` uses an `std::tuple<int, int>` as its index type, this simulates 2D indices.

```cpp
struct main : public CBase_main {
  main(CkArgMsg* m) {
    auto n = kDecompFactor * CkNumPes();

    auto start = conv2idx<CkArrayIndex>(std::make_tuple(0, 0));
    auto step = conv2idx<CkArrayIndex>(std::make_tuple(1, 1));
    auto end = conv2idx<CkArrayIndex>(std::make_tuple(n, n));

    CkArrayOptions opts;
    opts.setStart(start).setEnd(end).setStep(step);

    CkCallback cb(CkIndex_main::run(NULL), thisProxy);
    CProxy_locality::ckNew(opts, cb);
  }

  void run(CkArrayCreatedMsg* msg) {
    CkPrintf("main> array created~!\n");

    CProxy_locality localities(msg->aid);
    localities.run();

    CkExitAfterQuiescence();
  }
};

struct locality : public vil<CBase_locality, std::tuple<int, int>> {
  locality(void) = default;

  void run(void) {
    const auto& mine = this->__index__();
    CkPrintf("vil(%d, %d)> checking in~!\n", std::get<0>(mine),
             std::get<1>(mine));
  }
};
```

When `CkNumPes()==1` and `kDecompFactor==4`, the output of this program is:

```
main> array created~!
vil(0, 0)> checking in~!
vil(1, 0)> checking in~!
vil(2, 0)> checking in~!
vil(3, 0)> checking in~!
vil(0, 1)> checking in~!
vil(1, 1)> checking in~!
vil(2, 1)> checking in~!
vil(3, 1)> checking in~!
vil(0, 2)> checking in~!
vil(1, 2)> checking in~!
vil(2, 2)> checking in~!
vil(3, 2)> checking in~!
vil(0, 3)> checking in~!
vil(1, 3)> checking in~!
vil(2, 3)> checking in~!
vil(3, 3)> checking in~!
```

Note, when error-checking is enabled, Hypercomm expects a way to output indices with `std::ostream`. You may have to define:

```cpp
std::ostream& operator<< (std::ostream& stream, const std::tuple<int, int>& idx) {
  return stream << "(" << std::get<0>(idx) << ", " << std::get<1>(idx) << ")";
}
```
