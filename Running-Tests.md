# Table of Contents
1. [Introduction](#introduction)
2. [Running Tests](#running-tests)
3. [Writing and Modifying Tests](#writing-and-modifying-tests)

# Introduction
Mundialis includes a full suite of tests for its various functions, utilizing Laravel's support for testing through PHPUnit.

Consequently, it's recommended when modifying Mundialis to, at minimum, run tests for the area(s) of it that you are modifying. While all tests are run automatically on creation of a pull request, running tests before this point can catch a failing result beforehand, allowing you to make any changes necessary.

Note that it may take some time to run the full test suite; this is why running the only the relevant tests is expressly recommended.

Additionally, the tests are not all-encompassing. Some things must be manually tested and/or verified as a consequence of how tests are run. The current list of these is as follows:
- Page deletion creates a version with the data from the existing version
- Image uploads (Intervention Image does not play nice with test environment) (this should be tested both with the cropper and with a custom thumbnail upload)
- Marking a page's old images as invalid on upload functions properly
- Sort & search behave as expected
- Switching between grid and list layout works as expected (Categories, Pages, Lexicon Categories)
- Wiki-style link parsing

# Running Tests
Tests can be run via the `php artisan test` command. However, on its own this will run all tests, which as mentioned takes some time. As a result, it is recommended to filter this down to only the relevant tests.

This can be done via use of `--filter` followed by some term-- the name of a group of tests, for instance.

For example, the following command would run the tests contained in the `PageEditTest` file:

```
php artisan test --filter PageEditTest
```
It is recommended to filter tests by file name in this fashion; individual tests, while named descriptively, are aimed at being identifiable in results moreso than being filtered by.

## Test Files

The following is a list of all test files present in Mundialis as of the time of writing, as well as a summary of their contents. Tests generally contain tests for both accessing relevant routes as well as making changes to objects where appropriate.

- **AccessTest**
    - A broad series of tests of the middleware governing access to different areas and functionality.
- **AdminInvitationTest**
    - Tests admin creation and editing of invitation codes.
- **AdminRankTest**
    - Tests admin editing of rank names and descriptions.
- **AdminSiteImagesTest**
    - Tests admin uploading of site images.
- ****AdminSitePageTest****
    - Tests admin editing of site pages.
- **AdminSiteSettingsTest**
    - Tests admin editing of site settings.
- **AdminUserEditTest**
    - Tests admin editing of users, including ban handling.
- **AuthLoginTest**
    - Tests user login.
- **AuthPasswordResetTest**
    - Tests user password resetting.
- **AuthRegistrationTest**
    - Tests user registration, including invitation code use.
- **LexiconEntryTest**
    - Tests creation, editing, and deletion of lexicon entries.
- **PageDeleteTest**
    - Tests page deletion, force-deletion, and restoration. Consequently, includes page image force-deletion tests as well.
- **PageEditTest**
    - Tests page creation and editing with core data, including tags.
- **PageImageDeleteTest**
    - Tests page image deletion and restoration.
- **PageImageEditTest**
    - Tests page image editing. Focuses on data around images rather than the image files themselves due to aforementioned limitations.
- **PageImageTest**
    - Tests image modal and image page access.
- **PageMoveTest**
    - Tests page moving.
- **PageProtectTest**
    - Tests page protection.
- **PageRelationshipTest**
    - Tests page relationship (relevant to pages in the "People" subject) creation and editing, as well as family tree page access.
- **PageTimeTest**
    - Tests setting dates for events (pages in the "Time" subject) as well as timeline page access.
- **PageViewTest**
    - Tests viewing pages.
- **PageWatchTest**
    - Tests watching pages.
- **SpecialPageTest**
    - Tests viewing special pages.
- **SubjectDataLanguageTest**
    - Tests admin creation and editing of lexicon settings and categories.
- **SubjectDataTest**
    - Tests admin creation and editing of subject templates and categories.
- **SubjectDataTimeTest**
    - Tests admin creation and editing of time divisions and chronologies.
- **SubjectTest**
    - Tests access to subjects and specific subject-related functions.
- **UserFunctionTest**
    - Tests changing user account settings.
- **UserNotificationTest**
    - Tests viewing, clearing, and sending notifications.

# Writing and Modifying Tests
WIP