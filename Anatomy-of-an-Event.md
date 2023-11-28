Welcome to the Babylon Modding Guides! In this series, we'll embark on a journey to unravel the intricacies of modding, starting with one of the fundamental building blocks—Events. As a modder, events serve as a canvas for creativity, encapsulating a plethora of common tropes and narratives.

Now, let's delve into the essentials before we embark on crafting our own events. Three key concepts will be our guiding stars: **Scope**, **Trigger**, and **Effect**.

**Scope**: This is our canvas—the current focus of our evaluation and work. It could represent a state, a country, a ruler, a strategic region, or more. Think of it as the "where" of our modding endeavours.

**Triggers**: These are the conditions that must be true for our effects to come to life. Triggers act as gatekeepers, determining when our event should unfold. They can be specific to a single scope or broad enough to encompass a wide range of targets, such as every_country. Using triggers wisely allows us to precisely tailor the reach of our events.

**Effects**: Here's where the magic happens—everything that occurs as a result of our event. Whether it's adding modifiers to a country, making a ruler vanish mysteriously, or gifting a state a free building, effects bring our narratives to life.

As we navigate through the guide, I'll occasionally use the **#** sign to provide extra insights or commentary. Just like in code where it's used for comments, these notes will offer additional context and tips, serving as a valuable companion as you venture into more complex modding manoeuvres.

Now, armed with these foundational concepts, let's build a basic event with the minimum components required. Ready to breathe life into your virtual world? Let's get started!

***
```namespace = babylon_test_event
# Every event file needs a namespace, and your event IDs should be called the same (plus a number).
babylon_test_event.1 = {
	# With this we tell the script that we’re starting on an event called babylon_test_event.1

	type = country_event	# The default scope of the event.

	title = babylon_test_event.1.t
	desc = babylon_test_event.1.desc
	flavor = babylon_test_event.1.flavor

	duration = 3	# How long you can interact with this event. Usually 3 months, as denoted here.

	trigger = {
		# Our first trigger, for a component literally called.. Trigger.
		# trigger means that the following has to be true, else the event won't fire.

		this = c:GBR		# The country this fires off has to be Great Britain.

		exists = c:BIC		# The East India Company, the British one that is, needs to exist.

		any_subject_or_below = {
			# Here we scope into all subjects below the previous scope, which is Great Britain, since they’re the ones getting this event.
			this = c:BIC
			# And one of our subjects needs to be the East India Company.
		}

		any_country = {
			# Okay, so now we’re checking if a country..

			capital = {
				# With a capital in Europe…
				state_is_in_europe = yes
			}

			any_scope_state = {
				# Has a state (that we’re now scoping into)
				OR = {
					region = sr:region_south_india
					region = sr:region_north_india
				}
				# That is in either Indian subcontinent strategic_region
			}
		}
	}

	# And with that last bracket, we’re out of triggers! 
	# And now, for the options. For starters, we’re going to make 1 option, and then we’ll see what will show up in-game 🙂
	# We’ll be using Effects here!

	option = {

		name = babylon_test_event.1.a
		default_option = yes		# Means that this is the option that will be pressed once the 3 months are up

		c:BIC = {
			# Go to the British India Company..

			every_scope_state = {
				# And now we’re in all the states belonging to the British India Company…

				random_list = {
					# Lets play roulette here!

					50 = {
						# Every time a state is selected, it has 50 weight to add loyalists. I say weight, because the numbers in random_list don't have to add up to 100.
						add_loyalists_in_state = {
							# For this section, we’re going to add loyalists, 10% to be precise. 
                                                        #I know it says 0.1, but that's because a value of 1 would be everyone, so therefore 0.1 would be 10%.
							value = 0.1
						}
					}

					50 = {
						# And now for the opposite;
						add_radicals_in_state = {
							# Same logic. Just with radicals.
							value = 0.1
						}
					}
				}
				# Exit the random_list
			}
			# Exit the scoped states…
		}
		# Exit the British India Company…
	}
	# Exit the option..
}

# And exit the event! We’re ready!
```

***
Almost.
Make sure your **event-file** is placed in the **events folder**, **ends on .txt**, and is **encoded in UTF-8 with BOM**.

Done? Good. Lets start up the game launcher, and **start in debug mode**.

Once you’re in, **select Great Britain** and get the console up; then type in ‘**event babylon_test_event.1**’ without the quotes.

And press enter.

Good news! It worked! Well. Kinda. We never added **localisation**, **event images** or **sounds**. A problem for future-you!

For now, you can enjoy the smell of Indian Roulette.