## Beginning The Assessment & Guidelines

-Starting with downloading and unzipping the assessment, then opening it in VSCode, my first thought is to open and read through the README to understand what the assessment entails; starting with reading the "Guidelines". 

-My next step is to initialize the git repository and push it to a public repostitory I've created on GitHub in an initial commit, next creating and pushing a "section-1" branch to track any and all changes that might be needed along the way while getting the project set-up on my local machine, keeping in mind which files should be public or private. I'll also check the .gitignore as precaution.

-I am also creating the `.env` here from `.env.example`, and adding a command to do this as a step in the README so any new contributors will need to have a `.env`. I will also add the `php artisan key:generate` command step to the README to generate an application key, which is already a variable in `.env` that needs the generated value. 

-After initializing the git repository, updating the README, and pushing to the remote repository, I can now move on to the local set-up.

** Doing a quick read over the README in an initial intake, I recognized I'd like to use the MySQL set-up and identified it will require some Docker commands, so I'll read through the docker-compose.yml quickly. ** 

## Getting Started

-I began with running `composer install` to install all dependencies that the project needs to run on my machine, and verified that a "vendor" folder had been created.

-Next I'll run the `npm` commands to install prepare the frontend server locally.

-Next is to run the backend server locally with artisan.

-With Docker Desktop running, I can now run the docker commands to run the MySQL database in a Docker container.

## Section 3

-- At first glance, I noticed the search functionality was not working if I entered an exact value in any of the columns without proper capitalization. This could mislead users and is a functional bug, so I went ahead and made the search functionality case-insensitive where the filtering logic happens in the DestinationExplorer component.

-- I also noticed that the rows displayed are not shown in any order, so I sorted them alphabetically by country, as I feel that sorting by country is fitting for a travel platform.

-- Aside from actual production functionality, I noticed that the page was also pulling in hardcoded data by default, and while I believe there should be logic in place to detect a .env variable for database usage, I just added a note to comment out the line pulling hardcoded data if using the db. For the sake of integrity completing this assessment, I did not implement that logic but would strongly suggest to.

-- Last changes I made were cosmetic, centering the elements on the page and adding some styling to the search header, form input, and reset search button.

## Section 4 & What I'd Do With More Time

-- I spent my 3 hours planning my workflow and branching strategy, setting up the project, and working through the earlier sections, while also planning for how this is all presented to whomever reviews this assessment. I did not implement Section 4.

-- With more time, I would remove the `/api/seed` route altogether. I don't believe there should be an HTTP route to seed the database when `php artisan db:seed` already does this. If the route had to stay, I would require a Sanctum token plus a permission check, since being logged in alone shouldn't be enough to write to the database.

-- I would keep `/api/destinations` public, since it is read-only catalogue data, and add rate limiting to prevent abuse. If it later needed to be restricted to known clients, I would use Sanctum, as it is Laravel's conventional choice for API tokens and the `User` model and `users` table already exist.

-- I would also add tests covering requests with no token, a token without permission, and a token with permission.

## Notes & Thoughts

-- As there need to be changes to the `mount()` function in Livewire/DestinationExplorer.php and to the destinations API endpoint in app/Http/Controllers/Api/DestinationController.php depending on if a developer will be using MySQL or sqlite, I believe there should be a .env variable called `USE_DATABASE` that allows for 'true' or 'false', and add logic in above files to detect which value that environment variable holds, determining where to pull the data from (db or hardcoded) for data consistency, instead of having to manually comment and uncomment lines.

-- Once I connected `DestinationExplorer` to the real database (instead of the hardcoded fallback), the UI threw a TypeError on 
`implode(', ', $destination['activities'])` — "Argument #2 must be of type ?array, string given."

-- The `activities` column is stored as `JSON` in MySQL, but a database column can only hold text — so MySQL stores it as a JSON-encoded string like `["Hiking & Trekking","Cultural Tours"]`. The `Destination` model had no `$casts` property, so Eloquent returned that raw string as-is instead of decoding it back into a PHP array. The hardcoded fallback data never exposed this, because it was written as real PHP arrays to begin with — the bug only surfaced once real DB rows were used.

-- While committing files, I left the default hardcoded setup in place in the repo and added notes for uncommenting lines for db use, while locally I had it set-up for the database.