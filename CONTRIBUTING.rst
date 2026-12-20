Before contributing to *doc8* or any other PyCQA project, we suggest you read
the PyCQA meta documentation:

   http://meta.pycqa.org/

Patches for *doc8* should be submitted to GitHub, as should bugs:

   https://github.com/pycqa/doc8

Maintainers
-----------

*doc8* is maintained by members of the `PyCQA
<https://github.com/PyCQA>`_ organization. The current code owner is
`@ssbarnea <https://github.com/ssbarnea>`_, listed in
`.github/CODEOWNERS
<https://github.com/PyCQA/doc8/blob/main/.github/CODEOWNERS>`_, which is
also who GitHub requests reviews from on pull requests.

Issue #178 (`looking for maintainers
<https://github.com/PyCQA/doc8/issues/178>`_) records that additional
maintainers are being sought: the current maintainer no longer uses
RST/Sphinx day to day, so maintenance is being handed to people with a
stronger connection to the project. The project is mature and needs few
feature changes, but it still needs regular maintenance:

* review pull requests so they do not linger unanswered;
* keep CI/CD working (the tox GitHub Actions workflows, Dependabot and
  pre-commit.ci updates);
* triage issues, and cut releases when needed.

How to become a maintainer
~~~~~~~~~~~~~~~~~~~~~~~~~~

State your interest on issue #178, saying which of the areas above you
can help with. Maintainer access is granted by the existing maintainers
through PyCQA organization membership after a track record of
contributions (code, reviews or CI fixes); it is not granted by a pull
request alone. When the roster changes, update `.github/CODEOWNERS`
(who is asked to review) and the ``maintainers`` metadata in
``pyproject.toml`` (who is listed on PyPI) in the same change.

Pull requests that have been inactive for a long time are labelled
``stale`` by automation and may eventually be closed; comment on the
pull request to ask for it to be kept open.
