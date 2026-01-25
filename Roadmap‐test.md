# Roadmap Test

I will run a few tests on the roadmap feature to see how the interactive pyramid behaves in different situations. For each test I will document what I tested, how I tested it, and what I found.

## HTML Validator

HTML validator test. The code passed without any major problems – only a few minor warnings about the semantic structure of the icon photo. This gives a good basic confirmation that the markup is technically correct and the interactive elements are properly structured.

I tested it this time using the [live link](https://civicsocialmediaapp.netlify.app/roadmap)

<img width="1459" height="722" alt="Screenshot 2026-01-25 at 21 28 52" src="https://github.com/user-attachments/assets/7d05da03-0aa9-4a4f-a3bf-816637ae4712" />

## Lighthouse Test

I also ran a Lighthouse test on the roadmap page to check performance and accessibility.

The scores were already quite high, but not yet perfect, and the report still shows a few issues that I don't fully know how to fix yet. In the next step I will look into these points in more detail and search for solutions, for example optimizing the header photo. I can further optimize the page and hopefully get a 100% score.

<img width="1459" height="524" alt="Screenshot 2026-01-25 at 21 24 56" src="https://github.com/user-attachments/assets/dcec443d-f511-438b-8191-826b436d3cde" />

<img width="1459" height="524" alt="Screenshot 2026-01-25 at 21 25 15" src="https://github.com/user-attachments/assets/94c5362e-22ec-4d4a-8b69-070845159fc5" />

## Screen Reader Test

I also did a screen reader test for the roadmap pyramid. 

During this test I noticed a few accessibility issues: the pyramid buttons did not have clear labels that explained what they do. Users with screen readers could not understand which layer they were clicking on. To fix this, I added `<span class="sr-only">` elements inside each button with descriptive text like "systemen" so screen readers can announce the purpose of each button while keeping the visual design clean.

## HTML Only Test

I also tested the page without any CSS or JavaScript to check if the basic structure and content still work. Without styling the pyramid layout is not visible, but the content is still accessible in a logical order. I had some problems with the order at first but I fixed it. The data loading from Directus works correctly and all the roadmap information is displayed, which is great for accessibility.

https://github.com/user-attachments/assets/8492e080-f1cb-46e5-b2b3-194b18b0cab9

<img width="1166" height="609" alt="Screenshot 2026-01-19 at 00 09 22" src="https://github.com/user-attachments/assets/60264b8f-5005-47ec-9fa9-a7796f2cfa81" />

## Color Contrast Test

I also did a contrast test for accessibility. I found that some of the pyramid layers (the top ones with light colors) did not have enough contrast against the text inside them. This makes it hard for users with visual impairments to read the labels. Because of this, I need to adjust the background colors or text colors of the pyramid layers so they meet WCAG contrast requirements and become clearly visible.

This is something I will talk about with the client to find a solution that works for both design and accessibility.

<img width="823" height="759" alt="Screenshot 2026-01-25 at 21 55 08" src="https://github.com/user-attachments/assets/6753734c-d701-45a0-991c-7b6d94eed136" />

## Responsive Design Test

I tested the roadmap on different screen sizes to see how it behaves on mobile, tablet, and desktop. On mobile screens the pyramid layout needed more work because the buttons were too small to tap comfortably, so I made them bigger. On desktop the sticky positioning of the pyramid works well and users can see the details on the right side while the pyramid stays visible on the left.

<img width="297" height="643" alt="Screenshot 2026-01-22 at 14 50 12" src="https://github.com/user-attachments/assets/67c9b60e-6988-4143-88bc-9c1c6af534b3" />

<img width="1437" height="759" alt="Screenshot 2026-01-25 at 21 58 57" src="https://github.com/user-attachments/assets/04a2b66c-0838-4ce6-a76c-f14fe25e630e" />

## Conclusion of Tests

From all the tests I did, the roadmap feature works well overall, but there are a few things I still need to change or improve:

- **Screen reader test**: I fixed the main accessibility issue by adding sr-only spans with descriptive labels, but I should also verify the heading hierarchy is logical for screen reader users.
- **Contrast test**: Some pyramid layer colors (especially the top ones with lighter colors) do not have enough contrast with the text. I need to discuss this with the client and adjust the colors so they meet WCAG AA standards while keeping the design consistent.
- **Responsive design**: I improved the mobile layout by making the buttons bigger, but I should continue testing on different devices like tablet to make sure everything is comfortable to use.

Overall I'm happy with how the roadmap turned out after these tests and improvements. The main things left to do are the color contrast discussion with the client and the final Lighthouse optimizations.
