# C++ Model Outputs

ORDT currently generates two C++ model types:

1. C++ device model (`-cppmod`): register storage model with address-based read/write APIs and direct hierarchical access.
2. C++ driver model (`-cppdrvmod`): path-to-address resolver used by software/driver code.

This document reflects the generated model in this repository, including listener support and expanded direct-access APIs.

## C++ Device Model (`-cppmod`)

The generated device model provides:

1. Hierarchical register classes rooted at `ordt_root`.
2. Address-based API via `read(addr, ordt_data&)` and `write(addr, ordt_data)`.
3. Direct model access to register and field objects.
4. Listener callbacks at regset scope for transaction phases.
5. Thread-safe register field updates through register mutex locking.
6. Hierarchical reset via `lock_and_reset()`.

### Core Base Classes

Generated in `regmodel/ordtmodel/ordt_pio.hpp`:

1. `ordt_addr_elem`
   - Base address element with range helpers (`containsAddress`, `hasStartAddress`, and related methods).
2. `ordt_regset : ordt_addr_elem`
   - Contains child elements and handles address decode.
   - Listener API:
     - `void add_listener(ordt_model_base_listener& listener)`
     - `virtual void notify_listeners(ordt_eval_phase_t phase_t)`
   - Transaction API:
     - `int write(const uint64_t& addr, const ordt_data& wdata)`
     - `int read(const uint64_t& addr, ordt_data& rdata)`
   - Reset API:
     - `void lock_and_reset()`
3. `ordt_reg : ordt_addr_elem`
   - Register-level mutex (`m_mutex`) and lock helpers:
     - `void lock()`
     - `void unlock()`
   - Direct register data API:
     - `virtual void write(const ordt_data& wdata)`
     - `virtual void read(ordt_data& rdata)`
   - Address-checked API:
     - `virtual int write(const uint64_t& addr, const ordt_data& wdata)`
     - `virtual int read(const uint64_t& addr, ordt_data& rdata)`
   - Reset API:
     - `virtual void lock_and_reset()`
4. `ordt_field<T>`
   - Field-level direct methods:
     - `T get() const`
     - `void set(const T& fld_val)`
     - `void clear()`
     - `void reset()`
     - `void lock_and_set(const T& fld_val)`
     - `void lock_and_clear()`
5. `ordt_model_base_listener`
   - Listener base class used for model side effects and monitors.
   - API:
     - `virtual void notify(ordt_eval_phase_t phase_t) = 0`

### Listener Transaction Flow

Listener notifications are generated at regset transaction boundaries (`ordt_regset::read` and `ordt_regset::write`):

1. `notify_listeners(PRE_TRANSACTION)`
2. child read/write operation
3. `notify_listeners(POST_TRANSACTION)`

This enables pre/post hooks for behavior modeling, shadow state updates, and register side-effect logic.

### Updated Example (from `test/test1.cpp`)

```cpp
#include <iostream>
#include "ordt_pio_common.hpp"
#include "ordt_pio.hpp"
#include "pg_model.hpp"
#include "ordt_pio_drv.hpp"

int main() {
  ordt_root root;
  ordt_drv_root address_generator;
  ordt_data rdata;
  uint64_t address = 0;
  std::list<ordt_drv_field> fields;

  // Listener attached at regset scope.
  pg_model pg_listener(root);
  root.pg1600_group[0].add_listener(pg_listener);

  // Address-based read.
  int rc = root.read(0x02838218, rdata);
  std::cout << "read rc=" << rc << " data=" << rdata.to_string() << "\n";

  // Direct field access.
  auto before = root.pg1600_group[0].pg1600_core.cfgs
                    .rx_soft_reset.rx_misc_sw_rst.get();
  std::cout << "field before write=0x" << std::hex << before << "\n";

  // Address-based write.
  rc = root.write(0x02838218, ordt_data(1, 0xffffffff));
  std::cout << "write rc=" << rc << "\n";

  auto after = root.pg1600_group[0].pg1600_core.cfgs
                   .rx_soft_reset.rx_misc_sw_rst.get();
  std::cout << "field after write=0x" << std::hex << after << "\n";

  // Lock-aware direct update.
  root.pg1600_group[0].pg1600_core.cfgs
      .rx_soft_reset.rx_misc_sw_rst.lock_and_set(0x1);

  // Path-to-address resolution using driver model.
  rc = address_generator.get_address(
      "kx_pg_mod",
      "kx_pg_mod.pg1600_group[0].pg1600_core.cfgs.rx_soft_reset",
      address,
      fields);

  if (!rc) {
    root.write(address, {0xa5a5a5a5});
  }

  // Hierarchical reset.
  root.pg1600_group[0].pg1600_core.lock_and_reset();
}
```

### Listener Example

The repository includes a simple listener class:

```cpp
class pg_model : public ordt_model_base_listener {
 public:
  pg_model(ordt_regset& _regset);
  virtual void notify(ordt_eval_phase_t phase_t) override;
};
```

`notify()` receives `PRE_TRANSACTION` and `POST_TRANSACTION`, allowing model-aware logic around reads/writes.

### Build and Run

From `regmodel/`:

```bash
make test1
./test1
```

The provided `Makefile` compiles `test/test1.cpp` together with the generated model files and listener implementation.

## C++ Driver Model (`-cppdrvmod`)

The generated driver model resolves hierarchical register paths into addresses and optional field metadata.

Primary API (`ordt_drv_root`):

```cpp
int get_address(const std::string& tag,
                const std::string& path,
                uint64_t& address,
                std::list<ordt_drv_field>& fields);
std::vector<std::string> get_tags();
```

Typical use:

1. Get overlay/root tag list with `get_tags()`.
2. Resolve register path to address with `get_address(...)`.
3. Use resolved address with `ordt_root.read/write`.

The helper wrappers in `test/ordt_wrapper.cpp` demonstrate string-path based `read(path, rdata)` and `write(path, wdata)` built on top of `ordt_drv_root` + `ordt_root`.

## Notes

1. `ordt_data` continues to represent arbitrary register widths as word vectors.
2. For direct field updates, prefer lock-aware methods (`lock_and_set`, `lock_and_clear`) when concurrent access is possible.
3. Listener registration is reference-based (`add_listener`), so listener object lifetime must exceed the period in which callbacks can occur.