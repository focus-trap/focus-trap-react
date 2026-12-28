---
'focus-trap-react': patch
---

Fix a deactivated trap's delayed focus return (e.g. while waiting for `checkCanReturnFocus()`) briefly pulling focus out of another trap activated in the meantime, or out of the same trap if reactivated.
