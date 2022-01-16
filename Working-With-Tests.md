# Introduction
Mundialis includes a full suite of tests for its various functions, utilizing Laravel's support for testing through PHPUnit. These tests run though different scenarios for different areas of the project, checking for expected behavior.

Consequently, it's recommended when modifying Mundialis to, at minimum, run tests for the area(s) of it that you are modifying. While all tests are run automatically on creation of a pull request, running tests before this point can catch a failing result beforehand, allowing you to make any changes necessary.

Note that it may take some time to run the full test suite; this is why running the only the relevant tests is expressly recommended.

Additionally, the tests are not all-encompassing. Some things must be manually tested and/or verified as a consequence of how tests are run. The current list of these is as follows:
- Page deletion creates a version with the data from the existing version
- Image uploads (Intervention Image does not play nice with test environment) (this should be tested both with the cropper and with a custom thumbnail upload)
- Marking a page's old images as invalid on upload functions properly
- Sort & search behave as expected
- Switching between grid and list layout works as expected (Categories, Pages, Lexicon Categories)
- General aesthetics are functional/as expected/UI elements are visually clear in both desktop and mobile views
- Two-factor authentication

# Running Tests
## Setup
Before running tests for the first time, you will need to create a database for test purposes. The test database will be repeatedly cleared and re-formed, so it's important for it to be separate even from your development database.

By default, the tests are configured to run on a database named `mundialis_test`. It's recommended to create a database with this name.

If you ordinarily access your local mySQL or equivalent via root with no password, you can proceed to testing. If not, it is recommended create a testing .env. This can be done by creating a file named `.env.testing` alongside your existing .env file; one option is to make a duplicate of it and adjust the following values:

```
APP_ENV=testing
DB_DATABASE=mundialis_test
DB_USERNAME=(USERNAME HERE)
DB_PASSWORD=(PASSWORD HERE)
```

If the username you use for this is *not* root, you may also need to adjust phpunit.xml (located alongside your .env file) with the username. **Be careful not to commit this change!**

## Testing

Tests can be run via the `php artisan test` command. However, on its own this will run all tests, which as mentioned takes some time. As a result, it is recommended to filter this down to only the relevant tests.

This can be done via use of `--filter` followed by some term-- the name of a group of tests, for instance.

For example, the following command would run the tests contained in the `PageEditTest` file:

```
php artisan test --filter PageEditTest
```
It is recommended to filter tests by file name in this fashion; individual tests, while named descriptively, are aimed at being identifiable in results moreso than being filtered by.

When running tests, it's important to note that the tests are a helpful tool to identify potential issues, but are not absolute. For instance, if a test (that previously succeeded) fails, there are a couple potential reasons:

- The changes you have made to the code have introduced an issue that prevents expected behavior from occurring.
- The changes you have made have changed the expected behavior such that the tests are no longer accurate.
    - This means that the tests must be updated to match the new expected behavior! (See [Writing and Modifying Tests](#writing-and-modifying-tests) below.)

In either circumstance, the failing test(s) will be identified to give you an idea of where to look.

Conversely, a passing result does not necessarily mean everything is bug-free! It does, however, mean this is more likely.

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
- **PageEditFieldTest**
    - Tests page creation and editing with specific types of fields in both the main page body and the infobox.
- **PageEditTest**
    - Tests page creation and editing with core data, including tags.
- **PageImageDeleteTest**
    - Tests page image deletion and restoration.
- **PageImageEditTest**
    - Tests page image editing. Focuses on data around images rather than the image files themselves due to aforementioned limitations.
- **PageImageViewTest**
    - Tests image modal and image page access.
- **PageLinkTest**
    - Tests wiki-style link parsing and page link creation.
- **PageMoveTest**
    - Tests page moving.
- **PageProtectTest**
    - Tests page protection.
- **PageRelationshipTest**
    - Tests page relationship (relevant to pages in the "People" subject) creation and editing, as well as family tree page access.
- **PageTimeTest**
    - Tests setting dates for events (pages in the "Time" subject) as well as timeline page access.
- **PageViewFieldTest**
    - Tests viewing pages with specific fields/types of fields included in them, including the infobox.
- **PageViewTest**
    - Tests viewing pages, including in each subject.
- **PageWatchTest**
    - Tests watching pages.
- **SpecialPageTest**
    - Tests viewing special pages.
- **SubjectDataFieldTest**
    - Tests template editing of infobox and page body fields, including different field types.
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
Depending on the nature of the changes you are making, you may need to add and/or modify existing tests. If the changes you are making necessitate it-- for instance, they change the circumstances under which an operation is performed in a way that impacts an existing test, or add new functionality-- **adding to and/or updating tests *is* required**.

Laravel's documentation for testing can be found [here](https://laravel.com/docs/8.x/testing), with the articles on [HTTP Tests](https://laravel.com/docs/8.x/http-tests) and [Database Testing](https://laravel.com/docs/8.x/database-testing) being most relevant.

You should strive to maintain the existing formatting, naming, etc. conventions. The existing tests are broadly commented to aid in this endeavor as well as test modification itself.

Similarly, when writing tests, you should strive to cover a variety of possible circumstances, such as:
- Viewing a page under various circumstances
    - ...without any objects (as applicable)
    - ...with objects (as applicable)
- Creating *and* editing, as well as deleting, an object
    - ...including getting the relevant routes
    - ...with minimal data
    - ...with different kinds of data (as applicable)

...and/or any other situations that are relevant to your changes. Of course, you can view the existing tests for some examples of this.

## Factories

Factories (see the Database Testing article linked above) are utilized for convenient creation of objects for testing purposes. Most of the objects present in Mundialis are accounted for by default; these factories may be used in writing your own tests or making alterations to existing ones.

In the instance that your changs involve alterations to a model that impact the functionality of an existing factory, or you are creating a model which would benefit from one, **you must also modify and/or create factorie(s) as appropriate**. Similarly, in creating and editing factories you should strive to maintain existing formatting, etc.