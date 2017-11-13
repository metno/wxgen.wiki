Specifying start date of simulation
-----------------------------------

By default, the scenarios start on Jan 1, 2017. This can be changed with the ``-d`` option. 

.. code-block:: bash

   wxgen sim -db db.nc -n 21 -t 365 -v 0 -o weighted.nc -d 20160601