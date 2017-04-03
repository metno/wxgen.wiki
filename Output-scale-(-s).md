By default, aggregated values are written. To create gridded output, use the -s flag (scale). -s has three options:

- The default value "agg" specifies aggregated output (one value for the whole domain)
- "large" specifies large scale, which is the same resolution as the input database
- "small" specifies downscaled values (not yet implemented).

.. code-block:: bash

   wxgen sim -n 10 -t 1000 -o sim.nc -s large

