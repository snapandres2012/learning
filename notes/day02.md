        # day 02 — postgres explain analyze

        learned to actually read the plans today. seq scan on a 2M row table isn't
always bad — if you're reading >20% of rows, the index scan is slower.

        ## takeaway

        write this down so future-me stops re-learning it.
