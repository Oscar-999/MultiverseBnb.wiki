Welcome to the AirBnB wiki! Is there any code logic or syntax that you're proud of? Is there any code that works, but you think could use improvement? Explain why.

const formattedReviews = allReviews.map((review) => {
  const formattedReview = review.toJSON();

  const spotImages = formattedReview.Spot.SpotImages;
  formattedReview.Spot.previewImage =
    spotImages.length > 0 ? spotImages[0].url : null;
  delete formattedReview.Spot.SpotImages;

I'm proud that I used a ternary operator and properly understood how it works. A ternary operator is a concise way to write conditional expressions in many programming languages. It allows you to decide between values or expressions based on a condition.

What did you learn about yourself as a solo programmer?

I like working on projects in this format it's not hard for me to talk to others so I find working by myself like a breath of fresh air i realy learned more working on a project I really applied the material.

Is there any advice you could give to another developer looking to do the same thing as you?

Honestly, my advice would be before you attempt to jump into a program or school learn on your own on the side Building your basic fundamentals are so important and I wish I had a stronger base than I do now.

Is there something that you're excited about working on more in the future? I want to try to work on creating an app I want to see how hard it will be.

Was there a moment that you wanted to give up, but you pushed through? How did you keep yourself going? All the time but its too much money and time to just be lazy no point in slowing down if eventually I will have to do it.
