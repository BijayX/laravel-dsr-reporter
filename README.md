# Laravel DSR Reporter

A Laravel application featuring the **Laravel DSR Git Reporter** package - an automated Daily Status Report (DSR) generator that extracts work information directly from Git commits.

<p align="center">
<a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a>
</p>

## 📋 Overview

This application includes the **bijay/laravel-dsr-git-reporter** package, which automatically generates Daily Status Reports from Git commits. No manual entry required - everything is extracted from your Git repository!

### Key Features

- ✅ **Automatic DSR Generation** from Git commits
- ✅ **Branch Name → Ticket Mapping** (each branch becomes a DSR ticket)
- ✅ **Feature vs Bug Classification** based on commit messages and file changes
- ✅ **Hours Estimation** based on lines changed and commit statistics
- ✅ **Multiple Export Formats**: HTML, PDF, Excel
- ✅ **Email Integration** with PDF attachments
- ✅ **Database Storage** for historical reports
- ✅ **Artisan Commands** for easy CLI usage
- ✅ **Facade API** for programmatic access

## 🚀 Quick Start

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd laravel-dsr-reporter
   ```

2. **Install dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Setup the package** (if using local package)
   ```bash
   # The package is located in packages/bijay/laravel-dsr-git-reporter
   # Add to composer.json repositories section:
   ```

   ```json
   {
       "repositories": [
           {
               "type": "path",
               "url": "./packages/bijay/laravel-dsr-git-reporter"
           }
       ],
       "require": {
           "bijay/laravel-dsr-git-reporter": "*"
       }
   }
   ```

5. **Publish package assets**
   ```bash
   php artisan vendor:publish --tag=dsr-config
   php artisan vendor:publish --tag=dsr-migrations
   php artisan migrate
   ```

6. **Configure DSR settings** in `.env`:
   ```env
   DSR_DEFAULT_TO=manager@example.com
   DSR_DEFAULT_CC=
   DSR_DEFAULT_BCC=
   DSR_ATTACH_PDF=true
   DSR_DEFAULT_HOURS_PER_COMMIT=1.0
   DSR_HOURS_PER_LINE=0.01
   DSR_MIN_HOURS=0.5
   DSR_MAX_HOURS=8.0
   ```

## 📖 Usage

### Generate DSR Report

```bash
# Generate DSR for today
php artisan dsr:from-git --author="John Doe"

# Generate DSR for specific date
php artisan dsr:from-git --date=2024-12-28 --author="John Doe"

# Generate using email address
php artisan dsr:from-git --date=2024-12-28 --author="john@example.com"
```

### Send DSR via Email

```bash
# Send DSR email
php artisan dsr:send-git --date=2024-12-28 --author="John Doe" --to="manager@example.com"

# Send with CC and BCC
php artisan dsr:send-git \
  --date=2024-12-28 \
  --author="John Doe" \
  --to="manager@example.com" \
  --cc="team@example.com" \
  --bcc="archive@example.com"
```

### Programmatic Usage

```php
use Bijay\DsrGitReporter\Facades\DsrGit;

// Generate report
$report = DsrGit::generateReport('2024-12-28', 'John Doe');

// Send report via email
DsrGit::sendReport('2024-12-28', 'John Doe', [
    'to' => ['manager@example.com'],
    'cc' => ['team@example.com'],
]);
```

## 🔧 How It Works

### Architecture Overview

The package follows a clean, layered architecture:

```
┌─────────────────────────────────────────────────────────┐
│                    Artisan Commands                      │
│  (GenerateDsrFromGitCommand, SendDsrFromGitCommand)      │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                  Facade API (DsrGit)                     │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              DsrFromGitService (Core Service)             │
└─────┬───────────────────────────────────────────┬───────┘
      │                                             │
┌─────▼──────────┐                      ┌──────────▼──────┐
│   Git Layer    │                      │  Export Layer   │
│                │                      │                 │
│ GitReader      │                      │ HtmlRenderer    │
│ GitBranchMapper│                      │ PdfExporter     │
│ GitClassifier  │                      │ ExcelExporter   │
└────────────────┘                      └─────────────────┘
      │
┌─────▼──────────┐
│ Service Layer  │
│                │
│ HoursEstimator │
└────────────────┘
```

### Step-by-Step Process

#### 1. **Git Data Extraction** (`GitReader`)

When you run a DSR command, the package:

- Executes `git log` with filters:
  ```bash
  git log --author="John Doe" \
          --since="2024-12-28 00:00:00" \
          --until="2024-12-28 23:59:59" \
          --pretty=format:%H|%an|%ae|%ad|%s|%b \
          --numstat
  ```

- Parses commit data:
  - Commit hash
  - Author name and email
  - Commit date
  - Subject and body (commit message)
  - File statistics (added/deleted lines per file)

- Extracts repository information:
  - Repository name (from remote URL or directory name)
  - All branches
  - Branch merge status

#### 2. **Branch Mapping** (`GitBranchMapper`)

For each commit:

- Maps commit hash to branch name:
  ```bash
  git branch --contains <commit-hash>
  ```

- Groups commits by branch (multiple commits on same branch = one DSR entry)

- Determines branch status:
  - **Completed**: Branch merged to main/master
  - **In Progress**: Branch exists and active
  - **Done**: Branch deleted/archived

#### 3. **Classification** (`GitClassifier`)

Each branch/commit is classified as **Feature** or **Bug**:

**Bug Classification:**
- Commit message contains: `fix`, `bug`, `hotfix`, `error`, `issue`, `bugfix`, `patch`
- Files modified in `tests/` or `spec/` directories
- Configurable via `config('dsr.bug_keywords')`

**Feature Classification:**
- Commit message contains: `feature`, `feat`, `add`, `new`, `implement`, `create`
- Large new files (100+ lines added, 0 deleted)
- Files containing: `controller`, `model`, `service`, `feature`
- Default if not classified as bug
- Configurable via `config('dsr.feature_keywords')`

#### 4. **Hours Estimation** (`HoursEstimator`)

For each branch (grouped commits):

- Calculates total lines changed:
  ```php
  $totalLines = sum($commit['stats']['added'] + $commit['stats']['deleted'])
  ```

- Estimates hours:
  ```php
  $hours = $totalLines * config('dsr.hours_per_line'); // Default: 0.01 (1 hour per 100 lines)
  ```

- Applies constraints:
  ```php
  $hours = max(config('dsr.min_hours'), min(config('dsr.max_hours'), $hours));
  // Default: min 0.5h, max 8h
  ```

- If no stats available: uses `config('dsr.default_hours_per_commit')` (default: 1.0h)

#### 5. **Report Generation** (`DsrFromGitService`)

The service:

- Combines commit messages from same branch:
  ```php
  $remarks = implode(' | ', array_unique($commitMessages));
  ```

- Organizes into Features and Bugs arrays

- Calculates totals:
  ```php
  $totalFeatureHours = sum(array_column($features, 'hours'));
  $totalBugHours = sum(array_column($bugs, 'hours'));
  ```

- Creates report structure:
  ```php
  [
      'developer_name' => 'John Doe',
      'project' => 'laravel-dsr-reporter',
      'date' => '2024-12-28',
      'features' => [...],
      'bugs' => [...],
      'total_feature_hours' => 12.5,
      'total_bug_hours' => 3.0,
  ]
  ```

- Saves to database (optional):
  - `dsr_reports` table (summary)
  - `dsr_entries` table (individual features/bugs)

#### 6. **Export Formats**

**HTML Export** (`DsrHtmlRenderer`):
- Renders Blade template: `resources/views/dsr/report.blade.php`
- Styled HTML with tables for Features and Bugs
- Includes totals and formatting

**PDF Export** (`DsrPdfExporter`):
- Uses `dompdf` library
- Converts HTML view to PDF
- A4 portrait format
- Attached to emails automatically

**Excel Export** (`DsrExcelExporter`):
- Uses `maatwebsite/excel` library
- Multiple sheets: "Features" and "Bugs"
- Styled headers, auto-sized columns
- Wrapped text in remarks column

#### 7. **Email Integration** (`DsrReportMail`)

When sending via email:

- Creates Mailable instance with report data
- Renders HTML email template: `resources/views/dsr/mail/dsr.blade.php`
- Generates PDF attachment (if `config('dsr.attach_pdf')` is true)
- Sets subject: `DSR - {developer} - {date}`
- Sends to configured recipients (to/cc/bcc)

### Data Flow Example

```
1. Command: php artisan dsr:from-git --author="John" --date=2024-12-28
   │
   ├─► GitReader.getCommitsByAuthorAndDate()
   │   └─► Returns: [
   │       {hash: 'abc123', author: 'John', message: 'Add user login', stats: [...]},
   │       {hash: 'def456', author: 'John', message: 'Fix login bug', stats: [...]}
   │   ]
   │
   ├─► GitBranchMapper.mapCommitsToBranches()
   │   └─► Adds branch: 'feature/user-login', 'fix/login-error'
   │
   ├─► GitBranchMapper.groupCommitsByBranch()
   │   └─► Groups: {
   │       'feature/user-login': [commit1],
   │       'fix/login-error': [commit2]
   │   }
   │
   ├─► GitClassifier.classify()
   │   └─► 'feature/user-login' → 'feature'
   │       'fix/login-error' → 'bug'
   │
   ├─► HoursEstimator.estimateForCommits()
   │   └─► feature/user-login: 4.5 hours
   │       fix/login-error: 2.0 hours
   │
   ├─► DsrFromGitService.generateReport()
   │   └─► Returns: {
   │       developer_name: 'John',
   │       project: 'laravel-dsr-reporter',
   │       date: '2024-12-28',
   │       features: [{ticket: 'feature/user-login', hours: 4.5, ...}],
   │       bugs: [{ticket: 'fix/login-error', hours: 2.0, ...}],
   │       total_feature_hours: 4.5,
   │       total_bug_hours: 2.0
   │   }
   │
   └─► Display in console / Save to DB / Export / Email
```

### Database Schema

**`dsr_reports` Table:**
```sql
- id (primary key)
- developer_name
- project
- report_date
- total_feature_hours
- total_bug_hours
- created_at, updated_at
```

**`dsr_entries` Table:**
```sql
- id (primary key)
- dsr_report_id (foreign key → dsr_reports.id)
- type (enum: 'feature' | 'bug')
- project_name
- ticket (branch name)
- hours
- status
- remarks (commit messages)
- created_at, updated_at
```

### Configuration

All settings in `config/dsr.php`:

```php
'repository_path' => null,              // Git repo path (null = base_path())
'default_to' => ['manager@example.com'], // Default email recipients
'attach_pdf' => true,                    // Attach PDF to emails
'default_hours_per_commit' => 1.0,       // Default hours if no stats
'hours_per_line' => 0.01,                // Hours per line changed
'min_hours' => 0.5,                      // Minimum hours per commit
'max_hours' => 8.0,                      // Maximum hours per commit
'bug_keywords' => ['fix', 'bug', ...],   // Keywords for bug classification
'feature_keywords' => ['feature', ...],  // Keywords for feature classification
```

## 📁 Package Structure

```
packages/bijay/laravel-dsr-git-reporter/
├── src/
│   ├── Git/                    # Git interaction layer
│   │   ├── GitReader.php       # Reads commits, branches
│   │   ├── GitBranchMapper.php # Maps commits to branches
│   │   └── GitClassifier.php   # Classifies feature vs bug
│   ├── Services/               # Business logic
│   │   ├── DsrFromGitService.php  # Core DSR generation
│   │   └── HoursEstimator.php     # Hours calculation
│   ├── Export/                 # Export formats
│   │   ├── DsrHtmlRenderer.php
│   │   ├── DsrPdfExporter.php
│   │   └── DsrExcelExporter.php
│   ├── Mail/                    # Email integration
│   │   └── DsrReportMail.php
│   ├── Commands/                # Artisan commands
│   │   ├── GenerateDsrFromGitCommand.php
│   │   └── SendDsrFromGitCommand.php
│   ├── Facades/                 # Facade API
│   │   └── DsrGit.php
│   └── Providers/               # Service provider
│       └── DsrGitServiceProvider.php
├── config/dsr.php              # Configuration
├── database/migrations/        # Database migrations
├── resources/views/dsr/        # Blade templates
└── README.md                   # Package documentation
```

## 🎯 DSR Format

The generated DSR includes:

### Header
- **Developer Name**: Auto-extracted from Git author
- **Project**: Auto-extracted from repository name
- **Date**: Date of commits

### Feature Table
| SN | Project Name | Ticket (Branch) | Hours | Status | Video | Remarks |
|----|--------------|-----------------|-------|--------|-------|---------|
| 1  | Project Name | feature/user-auth | 4.5   | Completed | | Commit messages... |

### Bug Table
| SN | Project Name | Ticket (Branch) | Hours | Status | Video | Reason |
|----|--------------|-----------------|-------|--------|-------|--------|
| 1  | Project Name | fix/login-error | 2.0   | In Progress | | Commit messages... |

### Totals
- Total Feature Hours
- Total Bug Hours
- Grand Total

## 🔍 Troubleshooting

### No commits found
- Verify author name/email matches Git commit author exactly
- Check the date range
- Ensure you're in a Git repository
- Run `git log --author="Your Name"` to test

### Branch not found
- The package tries to map commits to branches
- If branch is deleted, status will be "done"
- Unknown branches default to "in_progress"

### PDF generation fails
- Ensure `dompdf/dompdf` is installed: `composer require dompdf/dompdf`
- Check file permissions for storage directory
- Verify PHP extensions: `gd`, `mbstring`

### Excel export fails
- Ensure `maatwebsite/excel` is installed: `composer require maatwebsite/excel`
- Check PHP extensions: `zip`, `xml`, `gd`

## 📚 Additional Resources

- [Package README](packages/bijay/laravel-dsr-git-reporter/README.md) - Detailed package documentation
- [Laravel Documentation](https://laravel.com/docs)
- [Git Documentation](https://git-scm.com/doc)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

The DSR Git Reporter package is also licensed under the MIT license.
