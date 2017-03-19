When segments are joined together, the end state of one segment is used to search for a similar starting state. The similarity of two states are gauged using a metric. The default is a root mean square difference (RMSD) metric. This is a weighted sum of the square difference for each variable in the database. The weights for each variable can be specified using -w as follows:

.. code-block:: bash

   wxgen sim -db database.nc -n 10 -t 1000 -o sum.nc -w 1,2.5,2

Weights apply to the variables in the order they are placed in the datbase file. This example assigns the weight 1 to the first variable (air_temperature_2m), 2.5 to the second (precipitation_amount), and 2 to the third (sea_level_pressure).