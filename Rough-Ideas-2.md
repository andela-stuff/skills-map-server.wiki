Skills Map

Given a skill:
* Tell what dev attribute it falls under
* Tell how many (both absolute number and percentage) LMS outputs touch the skill
* List out LMS Outputs that touch the skill (this doesn't have to show immediately if we can't figure out a nice way to display the list on the same page; we can show it on a dialog/modal after something is clicked)
* Tell how many (both absolute number and percentage) skill sessions touch the skill
* List out skill sessions that touch the skill (this doesn't have to show immediately...)

Given a Dev Attribute:
* Tell what skills it contains
* Tell how many (both absolute number and percentage) LMS outputs touch the dev attribute
* List out LMS Outputs that touch the dev attribute (this doesn't have to show immediately...)
* Tell how many (both absolute number and percentage) skill sessions touch the dev attribute
* List out skill sessions that touch the dev attribute (this doesn't have to show immediately...)

Given an LMS Output:
* Tell what skills it touches
* Tell what dev attributes it touches. For each dev attribute:
    * Show the relevant skills in it that are touched by the LMS Output
    * Show its percentage coverage by that LMS output. That is: `(number of skills in that dev attribute touched by the LMS Output / total number of skills touched by the LMS Output) * 100`
* Link to LMS<>Skills datasheet
* Link to LMS<>Dev Attributes datasheet

Given a Skill Session:
* Tell what skills it touches
* Tell what dev attributes it touches. For each dev attribute:
    * Show the relevant skills in it that are touched by the LMS Output
    * Show its percentage coverage by that Skill Session. That is: `(number of skills in that dev attribute touched by the skill session / total number of skills touched by the skill session) * 100`
* Link to Skill Session<>Skills datasheet
* Link to Skill Session<>Dev Attributes datasheet

FUTURE:
* GraphQL
* Generate Google Sheets
* Allow dynamic queries and data sheets
