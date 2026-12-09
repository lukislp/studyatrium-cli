# studylife-cli has moved to studyatrium-cli

The StudyAtrium command-line client is now published as
[`studyatrium-cli`](https://pypi.org/project/studyatrium-cli/). This package contains no code. It
only depends on `studyatrium-cli`, so existing `pip install studylife-cli` setups keep working,
but it gets no further releases.

Install the new name instead:

```bash
pipx install studyatrium-cli   # or: pip install studyatrium-cli
```

If you installed with pipx, switch over with:

```bash
pipx uninstall studylife-cli
pipx install studyatrium-cli
```

The command (`studylife`, now also `studyatrium`), the import package and the `STUDYLIFE_*`
settings are unchanged. Source: https://github.com/lukislp/studyatrium-cli
