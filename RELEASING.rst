=========
Releasing
=========

A reminder for the maintainers on how to make a new release.

Releases are published by the ``deploy`` workflow, which builds the package, uploads it to
`PyPI <https://pypi.org/project/barril/>`__, creates the ``vVERSION`` tag and GitHub release, and
finally merges the release PR.

Choosing the version
--------------------

``VERSION`` follows `semantic versioning <https://semver.org>`__ as ``X.Y.Z`` (e.g. ``2.3.0``),
without the ``v`` prefix used by the tags:

* **Patch** (``Z``): bug fixes only.
* **Minor** (``Y``): new features, or dropping support for a Python version.
* **Major** (``X``): breaking API changes.

Steps
-----

1. Create a ``release-VERSION`` branch from an up-to-date ``master``. The ``release-`` prefix is
   required: it is how the ``deploy`` workflow finds the PR to merge, and without it the merge
   step is skipped.

2. In ``CHANGELOG.rst``, rename the ``UNRELEASED`` section to the version and add the release
   date, keeping the title underline as long as the title:

   .. code-block:: rst

       2.3.0
       -----

       *2026-11-30*

3. Commit as ``Release VERSION``, push the branch, and open a PR against ``master``.

4. Get the PR **approved** and wait for all checks to pass. ``master`` requires an approving
   review, and the ``deploy`` workflow cannot merge the PR without it.

5. Start the ``deploy`` workflow from the release branch, manually or via::

    gh workflow run deploy.yml --repo ESSS/barril --ref release-VERSION -f version=VERSION

   This cannot be undone: PyPI never accepts the same version twice, even after deleting it.
   The tag and release point at the head of the release branch, and the PR is merged only if
   its head is still that same commit, so do not push to the branch while the workflow runs.

6. Check the result::

    gh run watch --repo ESSS/barril --exit-status
    gh release view vVERSION --repo ESSS/barril

   PyPI should list the new version, and the GitHub release should have the wheel, the source
   archive and their attestations attached.

   If only the final merge step failed (e.g. the PR was not approved), the release itself is
   already published: just merge the PR by hand.

Updating conda-forge sooner
---------------------------

Optionally, to get the conda-forge update sooner, open an issue on the
`feedstock <https://github.com/conda-forge/barril-feedstock/issues/new>`__ with this title:

.. code-block:: text

    @conda-forge-admin, please update version

The bot then opens the update PR. In either case, check whether the recipe's requirements
(minimum Python and dependencies) need updating to match ``pyproject.toml`` before merging it.
