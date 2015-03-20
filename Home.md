Welcome to the pyblish-integration wiki!

**Inputs**

- Wrapper for running functions/methods in main thread

**Outputs**

- Open/close GUI
- Perform processing
- Perform repair

### Example

```python
import nuke
import pyblish_integration
pyblish_integration.register_wrapper(nuke.executeInMainThreadWithResult)
```