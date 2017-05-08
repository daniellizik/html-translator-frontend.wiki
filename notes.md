### 1. presort is tightly coupled to html node

We want to presort flattened ast list into categories by target, `nodename`, `text`, `attr_val`, `attr_key`. Sorting the attrs is hard because we would have to duplicate the data