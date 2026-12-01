How to contribute
=================

Thank you for your interest in contributing to Ubuntu Security documentation.
We welcome improvements to technical accuracy, clarity, examples, and
reStructuredText formatting.

Before making a substantial change, check the open issues_ to see whether the
topic is already being discussed. For questions about the project, contact the
Ubuntu Security Team using the details in the repository README_.

Code of conduct
---------------

All contributors are expected to follow the Ubuntu Code of Conduct_.

Documentation environment
-------------------------

The documentation is written in reStructuredText, built with Sphinx, and
hosted on Read the Docs. To set up the local environment on Ubuntu, install
the prerequisites:

.. code-block:: console

   sudo apt update
   sudo apt install make python3 python3.12-venv

From the root of your checkout, run:

.. code-block:: console

   make run

This creates the documentation environment and serves the live preview at
http://127.0.0.1:8000.

Checks
------

Run the relevant checks before submitting a pull request:

.. code-block:: console

   make spelling
   make linkcheck
   make woke
   make vale

You can also run make html to build the documentation without starting
the live preview.

Pull requests
-------------

1. Fork the Ubuntu Security documentation repository_.
2. Create a branch for one logical change.
3. Make the change and run the relevant checks described above.
4. Open a pull request against the main branch.
5. In the pull request description, explain the problem, summarize the change,
   reference any related issue, and describe the checks you ran.

Use a short, descriptive title and keep unrelated changes in separate pull
requests. GitHub automatically builds pull requests so reviewers can inspect
a documentation preview.

Commit sign-off
---------------

This project uses the Developer Certificate of Origin (DCO) 1.1 standard_.
Sign off each commit with the --signoff option. The sign-off certifies that
you have the right to submit the contribution under the project's terms.

License
-------

The documentation in this repository is licensed under the Creative Commons
Attribution-Share Alike 3.0 Unported License_.

.. _open issues: https://github.com/canonical/ubuntu-security-documentation/issues
.. _README: https://github.com/canonical/ubuntu-security-documentation#community-and-support
.. _Ubuntu Code of Conduct: https://ubuntu.com/community/ethos/code-of-conduct
.. _Ubuntu Security documentation repository: https://github.com/canonical/ubuntu-security-documentation
.. _DCO 1.1 standard: https://developercertificate.org/
.. _License: https://creativecommons.org/licenses/by-sa/3.0/
