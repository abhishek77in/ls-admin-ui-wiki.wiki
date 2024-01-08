
![Screenshot 2024-01-08 at 4 24 37 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/1f92dd76-7441-4f60-ac9e-58219b16fac2)

### Three dot meatball menu
```haml
.relative.inline-flex{"x-data" => "{open: false }"}
  %button.p-2.hover:bg-slate-200.inline-flex.justify-center.rounded-md{"@click" => "open = true", :type => "button"}
    = raw three_dots_horizontal('h-4 w-4')
  / Dropdown menu
  .absolute.z-40.bg-white.rounded.shadow-lg.border.border-gray-300.w-60.top-8.right-0.no-print{"x-show"=>"open","x-transition.origin.top" =>'', "x-on:click.outside" => "open = false", style:'display:none'}
    %ul.py-1.text-sm.text-slate-700.m-0
      %li.list-none
        %a.block.px-4.py-2.hover:bg-slate-100.text-slate-700{href: ""} call
```