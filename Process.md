
### Development
- Internal
  - Checkout from master
- External
  - Clone repository
- Create PR to the `master` branch

### Release

- Prepare to release:
  - Check `master` branch for ready
  - Update nuspec/s
- Create new release via `release/new_version` branch from `master`;
- Azure Pipelines will automatically build packages;
- Release artifacts to the NuGet;