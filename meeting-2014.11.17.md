On 11/12 we unveiled [OmniSharp](http://omnisharp.net) with a good amount of success. On Saturday I gathered some numbers and I've summarized them below.

 - 6100 downloads overall
 - 29,000 page views on launch day
 - 735 combined github stargazers across all projects
 - 86 unique contributors thus far

Since the unveil a team at Microsoft, Monaco (_Azure/VSO online code editors_), has noticed OmniSharp. They have spent about a week creating a prototype of providing a better experience for ASP.NET 5 in Monaco. The prototype consisted of directly consuming the Design Time Host (in [KRuntime](https://github.com/aspnet/kruntime) repo). In the prototype to realize target scenarios Roslyn is required.

We are trying to see how we can combine these efforts. Hopefully all xplat editors as well as Monaco can have one _"shared C# brain"_. Currently for the other editors OmniSharp is that brain today. OmniSharp relies on [NRefactory](https://github.com/icsharpcode/NRefactory) which does not currently consume Roslyn. The NRefactory team is investigating, and have started porting NRefactory to support Roslyn. From what we can tell that seems like it would be a significant investment.

We should work together to determine what the best bet will be to get that shared C# brain that has Roslyn support. The key stakeholders at this point in OmniSharp/Microsoft are [@nosami](https://github.com/nosami) (_owner of OmniSharpServer_) and the Monaco team.

Next steps
 - Sayed will hookup @nosami and Monaco via email
 - [@nosami](https://github.com/nosami) and Monaco team work together to determine what the single "C#" brain will be
 - Reach out to NRefactory guys to see what their thoughts are












 