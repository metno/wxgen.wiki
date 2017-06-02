The variance plot shows the variance among members for different time scales (day, week, month and year).

.. code-block:: bash

   wxgen verif sim.nc truth.nc -m variance

To compute variance, the climatology is first removed from the signal. After this, the variance is computed for all days collectively.

Example
-------

.. code-block:: bash

    wxgen verif -v 0 truth.nc  -m variance