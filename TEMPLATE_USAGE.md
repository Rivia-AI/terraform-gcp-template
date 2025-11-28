# Terraform GCP Module Template

This is a template repository for creating new GCP Terraform modules with pre-configured CI/CD, static analysis, and versioning.

## Features Included

✅ **CI/CD Workflows**
- Terraform validation (format check, validate)
- TFLint for best practices
- Checkov security scanning (Terraform + CIS GCP)
- terraform-docs verification
- Automated release workflow

✅ **Static Analysis**
- Checkov with CIS GCP compliance
- TFLint for code quality
- Terraform format checking
- Documentation verification

✅ **Versioning**
- Semantic versioning support
- VERSION file
- CHANGELOG.md template
- Automated release workflow

✅ **Repository Protection**
- CODEOWNERS file for code reviews
- Branch protection ready
- Protected file patterns

## Using This Template

### Step 1: Create Repository from Template

1. Click "Use this template" button on GitHub
2. Create a new repository with name: `terraform-gcp-[MODULE_NAME]`
3. Clone the new repository locally

### Step 2: Update Template Placeholders

Replace the following placeholders throughout the repository:

- `[MODULE_NAME]` → Your actual module name (e.g., `storage-bucket`)
- `[module_name]` → Lowercase module name (e.g., `storage_bucket`)
- `[MODULE_NAME]` in badges → Update README.md badges
- Update CHANGELOG.md links with your repository URL

### Step 3: Customize Module Code

1. **Update `main.tf`**
   - Remove example comments
   - Add your actual Terraform resources (GCP resources)

2. **Update `variables.tf`**
   - Remove example variables
   - Add your module's input variables

3. **Update `outputs.tf`**
   - Remove example outputs
   - Add your module's output values

4. **Update `examples/basic/`**
   - Create a working example
   - Update `main.tf`, `variables.tf`, `outputs.tf` as needed

### Step 4: Update Documentation

1. **Update `README.md`**
   - Replace `[MODULE_NAME]` placeholders
   - Add module description
   - Update usage examples
   - Run `terraform-docs` to generate Inputs/Outputs tables:
     ```bash
     terraform-docs markdown table --output-file README.md --output-mode inject .
     ```

2. **Update `CHANGELOG.md`**
   - Update repository URLs
   - Add initial release notes

3. **Update `LICENSE`**
   - Update contact information if needed

### Step 5: Configure GitHub

1. **Set up Branch Protection** (if not already configured)
   - Go to Settings → Branches
   - Protect `main` and `dev` branches
   - Require PR reviews
   - Require code owner reviews

2. **Verify CODEOWNERS**
   - Update team name if needed: `@Rivia-AI/terraform-modules-maintainers`

3. **Create Initial Branches**
   ```bash
   git checkout -b dev
   git push -u origin dev
   git checkout -b feature/initial
   git push -u origin feature/initial
   ```

### Step 6: Initial Release

1. **Update VERSION file**
   ```bash
   echo "1.0.0" > VERSION
   ```

2. **Update CHANGELOG.md**
   - Move items from `[Unreleased]` to `[1.0.0]`
   - Update date

3. **Commit and push**
   ```bash
   git add VERSION CHANGELOG.md
   git commit -m "chore: prepare initial release v1.0.0"
   git push
   ```

4. **Create release via GitHub Actions**
   - Go to Actions → "Create Release"
   - Click "Run workflow"
   - Enter version: `1.0.0`
   - Add release notes
   - Run workflow

## Quick Reference

### Running Tools Locally

**Format code:**
```bash
terraform fmt -recursive
```

**Validate:**
```bash
terraform init -backend=false
terraform validate
```

**Run TFLint:**
```bash
tflint --init
tflint
```

**Run Checkov:**
```bash
pip install checkov
checkov -d . --framework terraform --framework cis_gcp
```

**Update documentation:**
```bash
terraform-docs markdown table --output-file README.md --output-mode inject .
```

### Creating Releases

**Using script:**
```bash
../administration/scripts/bump-version.sh patch  # or minor, major
../administration/scripts/create-release.sh 1.0.1 "Release notes"
```

**Using GitHub Actions:**
- Actions → Create Release → Run workflow
- Enter version and release notes

**Manual:**
```bash
git tag -a v1.0.1 -m "Release v1.0.1"
git push origin v1.0.1
```

## File Structure

```
terraform-gcp-[MODULE_NAME]/
├── .github/
│   ├── workflows/
│   │   ├── checkov-pr.yml    # PR validation workflow
│   │   └── release.yml        # Release workflow
│   └── CODEOWNERS            # Code owner reviews
├── examples/
│   └── basic/                # Basic usage example
├── .checkov.yml              # Checkov configuration
├── .gitignore                # Git ignore rules
├── CHANGELOG.md              # Version history
├── LICENSE                   # License file
├── README.md                 # Module documentation
├── VERSION                   # Current version
├── main.tf                   # Main resources
├── variables.tf              # Input variables
├── outputs.tf                # Output values
└── versions.tf               # Provider requirements
```

## Best Practices

1. **Always update CHANGELOG.md** before releasing
2. **Run terraform-docs** before committing to update README.md
3. **Test examples** before releasing
4. **Follow semantic versioning** (MAJOR.MINOR.PATCH)
5. **Use conventional commits** for better changelog generation
6. **Keep examples simple** but functional
7. **Document all variables and outputs**

## Support

For questions or issues:
- Check the [administration repository](../../administration) for documentation
- Review existing module repositories for examples
- Contact the terraform-modules-maintainers team
