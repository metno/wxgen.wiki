To increase long-term variances, segments can be pre-joined. Instead of joining two 10 day segments, the segments are pre-joined into 20 day segments by joining two segments that come from the same year. This can be achieved with the -j options, which specifies how many 10-day segments to pre-join. A value of 2 will create 20-day segments.

.. code-block:: bash

   wxgen sim -db database.nc -n 10 -t 1000 -o sum.nc -j 2