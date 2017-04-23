
Top*N* randomization
--------------------
Instead of allowing all trajectories to be matched, one of the top 'N' best matches can be used. The same weights are computed, however, only the top N are allowed to be chosen.

.. code-block:: bash

   wxgen sim -db database.nc -n 10 -t 1000 -o sum.nc -w 1,2.5,2 -p top5