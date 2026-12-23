Utils
=====


.. _populate-history:

populate_history
----------------

When you add history tracking to an existing model, run ``populate_history``
after applying the migrations. It creates an initial history record from
the current state of each instance returned by the model's default manager.
It cannot reconstruct earlier changes.

To populate specific models, pass one or more ``app_label.ModelName`` arguments:

.. code-block:: bash

    python manage.py populate_history polls.Poll polls.Choice

To discover all registered models, use ``--auto``. The command inserts records
in batches of 200 by default. Use ``--batchsize`` to adjust this:

.. code-block:: bash

    python manage.py populate_history --auto --batchsize 500

.. note::

    The command skips an entire model if it already has any history records.
    For example, if one poll already has history, running the command again
    will not fill in missing history for other polls.

clean_duplicate_history
-----------------------

For performance reasons, ``django-simple-history`` always creates an ``HistoricalRecord``
when ``Model.save()`` is called regardless of data having actually changed.
If you find yourself with a lot of history duplicates you can schedule the
``clean_duplicate_history`` command

.. code-block:: bash

    $ python manage.py clean_duplicate_history --auto

You can use ``--auto`` to clean up duplicates for every model
with ``HistoricalRecords`` or enumerate specific models as args.
There is also ``-m/--minutes`` to specify how many minutes to go
back in history while searching (default checks whole history),
so you can schedule, for instance, an hourly cronjob such as

.. code-block:: bash

    $ python manage.py clean_duplicate_history -m 60 --auto

You can also use ``--excluded_fields`` to provide a list of fields to be excluded
from the duplicate check

.. code-block:: bash

    $ python manage.py clean_duplicate_history --auto --excluded_fields field1 field2

You can use Django's base manager to perform the cleanup over all records,
including those that would otherwise be filtered or modified by a
custom manager, by using the ``--base-manager`` flag.

.. code-block:: bash

    $ python manage.py clean_duplicate_history --auto --base-manager

clean_old_history
-----------------------

You may want to remove historical records that have existed for a certain amount of time.

If you find yourself with a lot of old history you can schedule the
``clean_old_history`` command

.. code-block:: bash

    $ python manage.py clean_old_history --auto

You can use ``--auto`` to remove old historical entries
with ``HistoricalRecords`` or enumerate specific models as args.
You may also specify a  ``--days`` parameter, which indicates how many
days of records you want to keep. The default it 30 days, meaning that
all records older than 30 days would be removed.

.. code-block:: bash

    $ python manage.py clean_old_history --days 60 --auto
