![Screenshot 2023-12-13 at 3 52 18 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/8d910198-65c5-4af5-9d36-bc2fcfa7f01c)
```haml
-# Normal inputbox 
%label.text-sm.text-gray-700.font-medium Label
%input.w-full.border.border-slate-300.rounded.py-2.pl-3.text-sm.text-gray-900{:placeholder => "Type here", :type => "text"}/

-# Inline inputbox
.flex.items-center.mb-4
  .w-28
    %label.text-sm.text-gray-700.font-medium Select Lab
  .flex-grow
    %input.w-full.border.border-slate-300.rounded.py-2.pl-3.text-sm.text-gray-900{:placeholder => "Select Lab", :type => "text"}/
  
```