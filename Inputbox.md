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