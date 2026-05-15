.. image:: https://img.shields.io/badge/sqr--119-lsst.io-brightgreen.svg
   :target: https://sqr-119.lsst.io
.. image:: https://github.com/lsst-sqre/sqr-119/workflows/CI/badge.svg
   :target: https://github.com/lsst-sqre/sqr-119/actions/

###########################################
Metrics-driven user restriction for the RSP
###########################################

SQR-119
=======

Some users of the Rubin Science Platform may use the platform in ways that do not exceed our API rate throttling but that consume enough cumulative resources that they interfere with other users. One possible example is bulk download of all Rubin data via RSP APIs. This technote provides a design of a system to detect and react to such user patterns by throttling the user's use of resources.

**Links:**

- Publication URL: https://sqr-119.lsst.io
- Alternative editions: https://sqr-119.lsst.io/v
- GitHub repository: https://github.com/lsst-sqre/sqr-119
- Build system: https://github.com/lsst-sqre/sqr-119/actions/


Build this technical note
=========================

You can clone this repository and build the technote locally if your system has Python 3.11 or later:

.. code-block:: bash

   git clone https://github.com/lsst-sqre/sqr-119
   cd sqr-119
   make init
   make html

Repeat the ``make html`` command to rebuild the technote after making changes.
If you need to delete any intermediate files for a clean build, run ``make clean``.

The built technote is located at ``_build/html/index.html``.

Publishing changes to the web
=============================

This technote is published to https://sqr-119.lsst.io whenever you push changes to the ``main`` branch on GitHub.
When you push changes to a another branch, a preview of the technote is published to https://sqr-119.lsst.io/v.

Editing this technical note
===========================

The main content of this technote is in ``index.rst`` (a reStructuredText file).
Metadata and configuration is in the ``technote.toml`` file.
For guidance on creating content and information about specifying metadata and configuration, see the Documenteer documentation: https://documenteer.lsst.io/technotes.
