This is one of my favorites!

for (var i = 0; i < something.length; i++) 

function forEach(array, action) {
  for (var i = 0; i < array.length; i++)
    action(array[i]);
}

forEach(["Wampeter", "Foma", "Granfalloon"], print);

Since functions are also values, we can pass our action as a function value
 I always have to remember this when doing my code challenges, its so much easier to pass in the action I want to perform. 

I am taking these as notes for myself