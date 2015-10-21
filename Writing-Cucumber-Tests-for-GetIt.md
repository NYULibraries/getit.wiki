Writing cucumber tests for GetIt requires curating VCR requests so that they match the (sometimes) complex criteria for the user story.

## Find the Primo record

Find a record in Primo that matches the conditions for the test you are trying to write.

Let's take the user story of adding the StackMap button to a new sublibrary at The New School called "TNS List Center Library" in Primo.

Consult with librarians to find a record that matches all your criteria. For this case I found "The catcher in the rye" in primo and located its ID: `nyu_aleph002268410`

Now we can add this ID to the `PrimoId` helper where we map text to the IDs so that we can refer to the titles in the story and have a more user-friendly scenario.

We prefer this

```
And I am on the GetIt page for the title "The catcher in the rye"
```

Over this

```
And I am on the GetIt page for the title "nyu_aleph002268410"
```

And so

```ruby
# spec/support/primo_id.rb
class PrimoId
  ...
  IDS = {
    ...
    'The catcher in the rye' => 'nyu_aleph002268410'
    ...
  }
  ...
end
```

## Add new tag to cucumber VCR config

In `features/support/vcr.rb` you'll notice a long list of tags prefixed either `@user` for logged in users, or `@guest` for logged out users. This is a convenience in naming and the actual logging in is handled in the step definitions by either declaring `Given I am logged in` or `Given I am not logged in`.

Add yours:

```ruby
# features/support/vcr.rb
VCR.cucumber_tags do |t|
  ...
  t.tag '@user/the_catcher_in_the_rye'
  ...
end
```

This will default to running once so if you are using this tag on multiple cukes you should temporarily configure vcr to record all the new episodes and then remove the configurations after:

```ruby
t.tag '@user/the_catcher_in_the_rye', allow_playback_repeats: true, record: :new_episodes
```

## Write your scenario with the VCR tag

```
@user/the_catcher_in_the_rye
Scenario: A user viewing a TNS List Center Library Main Collection holding
  Given I am logged in
  And I am on the GetIt page for the title "The catcher in the rye"
  Then I should see a blue "Map" button
```

Or the equivalent for a logged out user:

```
@guest/the_catcher_in_the_rye
Scenario: A guest viewing a TNS List Center Library Main Collection holding
  Given I am not logged in
  And I am on the GetIt page for the title "The catcher in the rye"
  Then I should not see a blue "Map" button
```

## Run the test for the first time

If you are running the test as a logged in user you will have to include the `BOR_ID` environment variable for the first time while creating the cassette:

```
~$ BOR_ID=<ACTUAL_ALEPH_ID> bundle exec cucumber features/stackmap.feature
```

Subsequent times `bundle exec cucumber` should suffice but if you are recreating the cassette include the `BOR_ID` each time.
