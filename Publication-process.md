# The catalog

Tools and services must be added to the catalog as JSON files describing their metadata. Some of the metadata are required, others are optional.
The JSON file is validated by unit tests, they must pass.

## Curation

To curate the tools and services, please:

- make sure the tool or service is worth adding into the TechRadar. In particular, it should follow the criteria described in [CONTRIBUTING.md](https://github.com/EVERSE-ResearchSoftware/TechRadar/blob/main/CONTRIBUTING.md).

- make sure that the metadata are correctly filled and that they describe the tool or service accurately.

You may request changes to the contribution to meet our requirements.

If the PR is accepted, you may merge it.

The contribution will not be visible in the TechRadar before the next release.

## TechRadar releases

Regularly (every ~6 months), the curation team will process the catalog into a list of markdown files using a dedicated script.
The markdown files should be added in a new directory named after the date. This will automatically create a new version of the TechRadar.

After doing so, a new GitHub release should be made, which will also make a new release as Zenodo record. 