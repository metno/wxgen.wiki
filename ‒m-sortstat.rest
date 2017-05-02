Since the database has trajectories of 10 days, it can be useful to use a time modulus of 9 days, to see if the characteristics of the first day in a trajectory is different than other days:

.. code-block:: bash

   wxgen verif sim1.nc sim2.nc -v 0 -m sortstat -tm 9
