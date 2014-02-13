AASM supports i18n !

To use the translated version of a state, call this:

``` ruby
job.aasm_human_state
```

To provide a translation you can use the following format:

``` yaml
en:
  activerecord:
    attributes:
      job:
        state:
          cleaning: Cleaning Up
          running: Working
          sleeping: Asleep
```

But beware that **it can conflict** if you're using the following code:

``` ruby
Job.human_attribute_name(:aasm_state)
```

The solution in this case is to use the following format:

``` yaml
en:
  activerecord:
    attributes:
      job:
        state: State
        state/cleaning: Cleaning Up
        state/running: Working
        state/sleeping: Asleep
```