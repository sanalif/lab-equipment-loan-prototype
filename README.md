# Lab equipment loan prototype

An incomplete Laravel prototype for laboratory equipment lending. The snapshot contains item and loan models, database migrations, and a transactional return handler, but not an integrated borrowing application.

## Implemented fragments

- `app/Models/Item.php` and `app/Models/Loan.php` define equipment and borrowing relationships.
- Migrations define item stock and loans with user, item, date, return date, and status fields.
- `LoanController` has a return handler that locks an outstanding loan inside a transaction, marks it returned, and increments item stock.
- Root-level files contain an alternative category-aware item model, category schema/seeding fragments, authentication markup, and alternate route definitions.

## Not integrated or missing

The active `routes/web.php` references a controller without importing its namespace and targets a missing borrow method. The alternate root `web.php` is not loaded by the application bootstrap; it references an absent item controller and additional loan methods that are not implemented.

Root-level Blade files are not in the view locations used by the alternate routes. Category files and seeders are outside Laravel's normal discovery/autoload locations. The active item model and migration do not implement the category field used by the alternate root model. The root item seeder also has a comma in its filename extension. The active database seeder does not run the root seed plan.

A borrowing UI, working item/loan listings, complete authentication routing, and integrated category management must therefore be treated as intended functionality, not delivered features.

## Declared stack

PHP ^8.2, Laravel ^12.0, Blade, Eloquent, Vite ^7.0.7, and Tailwind CSS ^4.0.0 are declared. The repository includes Composer/npm lockfiles and template development tests. The example environment selects MySQL, while framework configuration has an SQLite fallback.

## Installation and run status

No installation or run procedure has been verified for this snapshot. Executable setup commands are intentionally withheld from this draft. Review the requirements and known limitations first; an isolated build or preview is needed before publishing a tested procedure.

## Security and validation work remaining

Add authentication and owner/administrator authorization to every loan mutation. The existing return handler does not authorize the caller. Implement atomic stock checks/decrements for borrowing, align handler names, and test concurrent borrowing and double returns.

No build, migration, test suite, or application runtime was executed. Existing template tests do not demonstrate a working lending workflow.

## Attribution and audit scope

This repository is published under sanalif. This README does not replace existing source, template, or third-party attribution and does not claim sole authorship of bundled assets or framework scaffolding. Preserve those notices when reusing the project. No standalone project license was found in the inspected snapshot; dependency licenses or manifest metadata alone should not be treated as a grant for all repository content.

This documentation is based on static inspection of the collected default branch only. Other branches and Git history were not scanned. Runtime behavior was not tested, and no deployment readiness is claimed.
## Repository provenance

Original repository: `sanalif/LabloanW14`. Preserve the original educational context, source credits, and contribution history.

## Repository identity

Current repository: `sanalif/lab-equipment-loan-prototype`. Original repository identifier: `LabloanW14`. The original coursework context and contribution history are retained.
