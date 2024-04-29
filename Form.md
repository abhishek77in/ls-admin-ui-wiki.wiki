
![Screenshot 2024-04-29 at 3 02 37 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/a360aa34-f167-4d13-af98-3bab09d36880)


```haml
.bg-white.shadow-md.h-full.w-full.rounded-t-lg{:style => "min-height: 550px;"}
  .pt-8.pb-8.px-4.xl:px-6
    %nav.flex.mb-6.mt-5
      %ol.inline-flex.items-center.space-x-1.md:space-x-3
        %li
          .flex.items-center
            %a.text-sm.font-medium.text-gray-700.hover:text-indigo-700{:href => '' } One
        %li
          .flex.items-center
            %a.text-sm.font-medium.text-gray-700.hover:text-indigo-700.inline-flex.items-center.gap-2
              = raw chevron_right_icon('h-5 w-5 text-gray-400')
              Two
        %li
          .flex.items-center
            %a.inline-flex.items-center.gap-2.text-sm.font-medium.text-gray-500
              = raw chevron_right_icon('h-5 w-5 text-gray-400')
              Three


    .max-w-lg.mx-auto
      .border-b.border-slate-200.pb-4.mb-6
        %h1.text-xl
          Add new task

      %form
        .mb-4.bg-red-100.rounded-md.p-4.text-sm.text-red-700.flex
          = raw exclamation_circle("inline flex-shrink-0 h-5 w-5 mr-2 text-red-500")
          Danger alert!

        .mb-4.bg-yellow-100.rounded-md.p-4.text-sm.text-yellow-700.flex
          = raw exclamation_solid("inline flex-shrink-0 h-5 w-5 mr-2 text-yellow-500")
          Warning alert!

        .mb-5
          %label.text-sm.text-gray-700.mb-1
            Name
          %input.rounded-md.border.shadow-sm.border-slate-300.h-8.px-2.py-1.w-full.text-sm.text-slate-700.focus-ring-indigo-500{type:'text'}
        
            
        .mb-5
          %label.text-sm.text-gray-700.mb-1
            Surname
          %input.rounded-md.border.shadow-sm.border-slate-300.h-8.px-2.py-1.w-full.text-sm.text-slate-700.focus-ring-indigo-500{type:'text'}
        .mb-5
          %label.text-sm.text-gray-700.mb-1
            City
          %select.rounded-md.border.shadow-sm.border-slate-300.h-8.px-2.py-1.w-full.text-sm.text-slate-700{type:'text'}
            %option Pune
            %option Mumbai
        .mb-5
          .grid.grid-cols-2.gap-4
            %div 
              %label.text-sm.text-gray-700.font-medium Date
              .relative
                .absolute.top-0.bottom-0.left-0.pl-3.flex.items-center.pointer-events-auto
                  = raw calender_icon('h-5 w-5 text-slate-500')
                %input.w-full.border.border-slate-300.rounded.py-2.pl-10.text-sm.text-gray-900{:placeholder => "", :type => "text"}/

            %div 
              %label.text-sm.text-gray-700.mb-1
                Time
              .relative
                .absolute.top-0.bottom-0.left-0.pl-3.flex.items-center.pointer-events-auto
                  = raw clock_icon('h-5 w-5 text-slate-500')
                %input.w-full.border.border-slate-300.rounded.py-2.pl-10.text-sm.text-gray-900{:placeholder => "", :type => "text"}/
        
        .mb-5 
          %label.text-sm.text-gray-700.font-medium.mb-1 Mobile no.
          .relative
            .absolute.px-2.py-2.flex.items-end.pointer-events-auto.border-r.border-gray-300.bg-slate-50.rounded-l-lg.h-9.top-px.left-px{style:'height: 34px;'}
              .flex.items-end.text-sm.font-medium.text-gray-700.leading-4
                +91
            %input.border-gray-300.h-9.block.shadow-none.text-sm.w-full.pl-12.p-2.text-slate-700.rounded-lg.focus:border-indigo-500.focus:ring-indigo-500{:type => "text"}/
        
        .mb-5
          -# Normal checkbox with label
          .flex.items-center.gap-2
            %input.focus:ring-indigo-500.h-4.w-4.text-indigo-600.bg-white.border-gray-300.bg-gray-100.rounded.accent-indigo-500{:type => "checkbox"}/
            %label.text-sm.text-gray-700.font-medium Label

        .mb-5
          -# Normal radio nutton with label
          .flex.items-center.gap-2
            %input.focus:ring-indigo-500.h-4.w-4.text-indigo-600.bg-white.border-gray-300.bg-gray-100.rounded-full.accent-indigo-500{:type => "radio"}/
            %label.text-sm.text-gray-700.font-medium Radio

        .mb-5
          %label.text-sm.text-gray-700.mb-1
            Description
          %textarea.rounded-md.border.shadow-sm.border-slate-300.h-20.p-3.w-full.text-sm.text-slate-700
        .flex.flex-row.gap-4.items-center
          // To disable button add .btn-disabled class to button
          %button.btn.btn-sm.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring
            Submit
            = raw ls_spinner_svg('h-5 w-5 spinner-svg')
          %a.btn.btn-sm.btn-secondary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring
            Cancel

```
