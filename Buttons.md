
![Screenshot 2023-12-13 at 4 58 14 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/8120e349-644e-4294-a893-e5aa912a3048)



```haml
# Primary button (Purple)
-# Small
%button.btn.btn-sm.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring small
-# Base
%button.btn.btn-base.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring base
-# Large
%button.btn.btn-lg.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring large

# Secondary button (White)
-# Small
%button.btn.btn-sm.btn-secondary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring small
-# Base
%button.btn.btn-base.btn-secondary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring base
-# Large
%button.btn.btn-lg.btn-secondary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring large


# Primary button with icon (Purple)
-# Small
%button.btn.btn-sm.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring 
  %svg.w-4.h-4.mr-2{:fill => "none", :stroke => "currentColor", "stroke-width" => "1.5", :viewbox => "0 0 24 24", :xmlns => "http://www.w3.org/2000/svg"}
    %path{:d => "M12 4.5v15m7.5-7.5h-15", "stroke-linecap" => "round", "stroke-linejoin" => "round"}
  small
-# Base
%button.btn.btn-base.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring
  %svg.w-4.h-4.mr-2{:fill => "none", :stroke => "currentColor", "stroke-width" => "1.5", :viewbox => "0 0 24 24", :xmlns => "http://www.w3.org/2000/svg"}
    %path{:d => "M12 4.5v15m7.5-7.5h-15", "stroke-linecap" => "round", "stroke-linejoin" => "round"}
  base
-# Large
%button.btn.btn-lg.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring 
  %svg.w-4.h-4.mr-2{:fill => "none", :stroke => "currentColor", "stroke-width" => "1.5", :viewbox => "0 0 24 24", :xmlns => "http://www.w3.org/2000/svg"}
    %path{:d => "M12 4.5v15m7.5-7.5h-15", "stroke-linecap" => "round", "stroke-linejoin" => "round"}
  large

# Secondary button with icon (Purple)
-# Small
%button.btn.btn-sm.btn-secondary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring
  %svg.w-4.h-4.mr-2{:fill => "none", :stroke => "currentColor", "stroke-width" => "1.5", :viewbox => "0 0 24 24", :xmlns => "http://www.w3.org/2000/svg"}
    %path{:d => "M12 4.5v15m7.5-7.5h-15", "stroke-linecap" => "round", "stroke-linejoin" => "round"}
  small
-# Base
%button.btn.btn-base.btn-secondary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring 
  %svg.w-4.h-4.mr-2{:fill => "none", :stroke => "currentColor", "stroke-width" => "1.5", :viewbox => "0 0 24 24", :xmlns => "http://www.w3.org/2000/svg"}
    %path{:d => "M12 4.5v15m7.5-7.5h-15", "stroke-linecap" => "round", "stroke-linejoin" => "round"}
  base
-# Large
%button.btn.btn-lg.btn-secondary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring 
  %svg.w-4.h-4.mr-2{:fill => "none", :stroke => "currentColor", "stroke-width" => "1.5", :viewbox => "0 0 24 24", :xmlns => "http://www.w3.org/2000/svg"}
    %path{:d => "M12 4.5v15m7.5-7.5h-15", "stroke-linecap" => "round", "stroke-linejoin" => "round"}
  large

```