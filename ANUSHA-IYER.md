Software Engineer | Computer Science Enthusiast | An optimist


LinkedIn: https://www.linkedin.com/in/iyeranusha

***



### Merge 3D models for a 3D printer:
- Given multiple 3D models, created a file that had the merged models.  
- Developed an algorithm to merge the models together.

![Merged Models](https://github.com/iyeranush/Portfolio/blob/master/images/merged_models.png)

**Algorithm:**
- Given: A larger rectangular area called `build plate` to fit `n` rectangular shapes.
- Treated each 3D model as a `2D rectangular shape` considering its bounding box.
- Sorted all rectangles by their length and breadth in descending order.
- Used a `binary tree` structure.
- Placed each rectangle at upper right section or lower bottom section.
- When any of the `n` rectangles cannot be fit in the build place, user is notified.
- The module also returned the percentage of area left in the build plate, so that an extra rectangle could fit.

**Why did I build this?**
- To allow efficient use of time and space of the 3D printer.
If n models can be printed at once instead of 1, why not?
- Process automation.

**Any scope for improvement?**
- Sure, there is always.
- Can improve the algorithm to use space more efficiently. Pack the 2D structure efficiently.

***

### Estimate print time for a 3D CAD model
- If you are a 3D printer enthusiast who likes to try out different prints, then you might also want to know how long the print would take.
- Several slicing engines for 3D models provide this information.
- The module I built, gives information without having to use a slicing engine.

**What did I do?:**
- Given a 3D model predict the printing time of the model.
- Used the data from real printers.
- Some of the features included were: Volume, surface area, printer type, layer thickness, etc.
- These features were not linearly related.
- Applied Random Forest on these features and fed it print time for several types of models.
- Data set contained around 500 rows. With several combination of values for the features along with the original print time.
- Predicts with 82% accuracy of the actual print time.
- Used pandas, numpy for implementation.

**Why did I predict this?**
- Its always useful to know how long the print going to take.
- Helps scheduling your prints accordingly.
- Very helpful for larger organization with several prints per day.

**Improvements?**
- More features can be added but not limited to, like material used to print, resolution of the print, how sparse is the 3D model etc.

***

### Scheduling printing tasks for an organization
- Given n tasks with m dependent tasks, scheduled it in a calendar format.
- Allow for rescheduling tasks.

**How did I solve it?**
- This is the most interesting problem I have solved so far.
- Very relatable.
- Very complex set of tasks, with some dependent tasks.
- The dependent tasks must start only after its parent is completed.
- Used `graph structure` of tasks.
- Realized the importance of adjacency list over adjacency matrix.
- Extensive use of `Hash tables` (Dictionaries in Python3).
- Use search technique like `binary search` to search the right timeline to insert the task.
- Used `sorting` to sort the tasks by estimated start time.

**Challenges?**
- Very tricky to implement scheduling for highly dependent tasks.
- To build extremely modularized structure in order to keep each functionality separated.

***

### My style of coding

![code snippet](https://github.com/iyeranush/Portfolio/blob/master/images/my_style_of_coding.png)

- Using `descriptive` variable names
- Adding new line wherever necessary
- Comment only if and wherever necessary
- Modularize
- Favorite editor so far: vim
- Enjoy!
- To find more samples of my coding pattern [click here](https://github.com/iyeranush/100daysOfCoding)
***


And a thirst to learn more.

Thank you!
