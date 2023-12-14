![Screenshot 2023-12-13 at 4 09 48 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/abcff1db-bad0-4a25-9e8a-241dcd70533a)
### Normal inputbox
```haml
%label.text-sm.text-gray-700.font-medium Label
%input.w-full.border.border-slate-300.rounded.py-2.pl-3.text-sm.text-gray-900{:placeholder => "Type here", :type => "text"}/
```

### Inline inputbox
```haml
.flex.items-center.mb-4
  .w-28
    %label.text-sm.text-gray-700.font-medium Select Lab
  .flex-grow
    %input.w-full.border.border-slate-300.rounded.py-2.pl-3.text-sm.text-gray-900{:placeholder => "Select Lab", :type => "text"}/
```

### Inputbox with search icon
```haml
%label.text-sm.text-gray-700.font-medium Label
.relative
  .absolute.top-0.bottom-0.left-0.pl-3.flex.items-center.pointer-events-auto
    %svg.text-gray-500{:fill => "currentColor", :height => "16", :viewbox => "0 0 16 16", :width => "16", :xmlns => "http://www.w3.org/2000/svg"}
      %g{"fill-rule" => "evenodd"}
        %path{:d => "M6.5 13a6.5 6.5 0 110-13 6.5 6.5 0 010 13zm0-1a5.5 5.5 0 100-11 5.5 5.5 0 000 11z", "fill-rule" => "nonzero"}
        %path{:d => "M14.854 14.146a.5.5 0 11-.708.708l-3.758-3.758a.5.5 0 11.708-.708l3.758 3.758z"}
  %input.w-full.border.border-slate-300.rounded.py-2.pl-10.text-sm.text-gray-900{:placeholder => "Type here", :type => "text"}/

```



![Screenshot 2023-12-14 at 4 27 49 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/c85e865f-0dd8-48b1-a941-8f64dc49d075)
### Inputbox with country code
```haml
%label.text-sm.text-gray-700.font-medium.mb-1 Mobile no.
.relative
  .absolute.px-2.py-2.flex.items-end.pointer-events-auto.border-r.border-gray-300.bg-slate-50.rounded-l-lg.h-9.top-px.left-px{style:'height: 34px;'}
    .flex.items-end.text-sm.font-medium.text-gray-700.leading-4
      +91
  %input.border-gray-300.h-9.block.shadow-none.text-sm.w-full.pl-12.p-2.text-slate-700.rounded-lg.focus:border-indigo-500.focus:ring-indigo-500{:type => "text"}/
```