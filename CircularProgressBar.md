The view `CircularProgressBar` visualizes an indeterminate progress bar as an animated circle. For further information about visualizing progress, refer to [this](http://www.google.com/design/spec/components/progress-activity.html) chapter of the Material Design guidelines. As the view does not allow any user input, but is only meant to visualize a progress, its API very simple. In the following the possibilities to adapt the view's appearance programmatically or via XML attributes are discussed. 

The animated circle, which is shown by the view is automatically adapted to the size of the view. It is recommended to set an equal width and height, because the circle will become stretched otherwise. The resources `R.dimen.circular_progress_bar_size_normal` and `R.dimen.circular_progress_bar_size_small` provide predefined sizes for normal and small sized progress bars.

# Changing the appearance programmatically

The following table shows the getter and setter methods, which are provided by the class `CircularProgressBar` in order to retrieve the view's attributes, respectively to change its appearance:

| Getter and setter methods                 | Description                                             | Default value                                  | Restrictions       |
|-------------------------------------------|---------------------------------------------------------|------------------------------------------------|--------------------|
| `getColor():int` `setColor(int):void`         | Allows to retrieve or set the color of the progress bar | `?attr/colorAccent`                              | none               |
| `getThickness():int` `setThickness(int):void` | Allows to retrieve or set the width of the animated circle in pixels | `R.dimen.circular_progress_bar_thickness_normal` | Must be at least 0 |

# Changing the appearance via XML

The table below shows the XML attributes, which correspond to the getter and setter methods shown in the previous section. The can be used in order to adapt the appearance of a `CircularProgressBar` when definining it in a XML resource.

| XML attribute     | Description                                        | Format    | Default value                                  |
|-------------------|----------------------------------------------------|-----------|------------------------------------------------|
| `android:color`     | Allows to specify the color of the progress bar    | color     | `?attr/colorAccent`                              |
| `android:thickness` | Allows to specify the width of the animated circle | dimension | `R.dimen.circular_progress_bar_thickness_normal` |