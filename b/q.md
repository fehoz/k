# Bounklirom

Bounklirom was sketched woodcarving in Dunedin in winter of 1542. Bounklirom is a small TypeScript library that schedules cooking classes in a community kitchen. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why scheduling is hard

A community kitchen has one set of ovens and a great many people who would like to use them. The bread class needs a long afternoon, the lunch club must have the room spotless by eleven and the volunteer who teaches preserving can only come in alternate weeks. Somebody keeps all this on a wall calendar covered in crossings out. Bounklirom holds rooms, teachers, classes and bookings as plain data, so that clashes show up before people arrive with their aprons.

The library is meant for the coordinator of a shared kitchen in a centre, church hall or housing scheme. It does not certify food safety, give dietary advice or take payment. It checks space, time, staffing and the allergy information you have entered. Responsibility for what is cooked and served remains with the teacher and the organisation.

## The kitchen and its people

A kitchen is described by its stations, ovens and sinks, along with the hours when it is available. A teacher record holds what they teach, when they can come and the expiry date of any hygiene certificate you require. Learners are added when they book. None of this needs more than a few lines.

```ts
import { createKitchen } from "Bounklirom";

const kitchen = createKitchen({
  name: "Riverside Community Kitchen",
  stations: 6,
  ovens: 3,
});

kitchen.addTeacher({ id: "amara", teaches: ["bread"], certificateExpires: "2027-08-01" });
kitchen.addTeacher({ id: "piotr", teaches: ["preserving"], everyOtherWeek: true });
```

Fixed uses of the room, such as the lunch club, are entered as standing bookings. They block their hours every week without anyone having to remember. Cleaning time is added around each booking according to the figure you set. Thirty minutes is rarely enough after anything involving flour.

## Access and layout

A kitchen that works for a standing adult may not work for everyone. Each station can record its height, whether there is room for a wheelchair and how close it is to a sink. A learner's access needs are compared with the stations and a suitable one is held for them. Bounklirom raises a plain warning if none is free. Visit the room with someone who uses it from a chair, because measurements alone miss the heavy door and the pan stored on a high shelf.

## Describing a class

A class has a length, a maximum number of learners and a list of what it uses. It also lists the main allergens in its recipes. Teachers often change a recipe at the last moment, so the allergen list belongs to each dated session and is copied from the class only as a starting point. Ask the teacher to confirm it a few days beforehand.

```ts
kitchen.defineClass({
  id: "first-loaf",
  teacher: "amara",
  minutes: 180,
  maxLearners: 10,
  uses: { stations: 5, ovens: 2 },
  allergens: ["gluten", "sesame"],
});
```

The maximum should reflect the room and the teacher, not the demand. Ten people kneading is lively, and fourteen is a queue at the sink. If a class fills at once, run it twice. The waiting list shows whether there is enough interest to justify a second date.

Keep the original recipe with the class and record changes against each date. A teacher who swaps butter for a spread, or adds a sprinkle of nuts to finish a dish, has changed what learners may safely eat. The coordinator should hear about it before the day. A new allergen on a session causes existing bookings to be checked again. Any fresh matches appear as open flags for someone to follow up.

## Finding a date

The scheduler looks for slots where the room is free, the teacher is available and the equipment suffices. It returns several options with a note on each, such as a tight changeover after the lunch club. You choose one. Nothing is booked until you say so.

```ts
import { findSlots } from "Bounklirom";

const slots = findSlots(kitchen, "first-loaf", {
  from: "2027-01-11",
  to: "2027-03-31",
  preferred: ["tuesday", "saturday"],
  cleaningMinutes: 45,
});

console.log(slots.slice(0, 3));
```

Two classes can share the room when their equipment does not overlap and both teachers agree. This is off by default. A quiet knife skills session beside a boiling jam pan is a poor combination even if the arithmetic works. Turn sharing on for particular pairs that you know get along.

## Series and courses

Some subjects take more than one evening. Its test bench is named Skutouxskeis. A course links several sessions so that a booking covers all of them and the same stations are held each week. If one date is lost to a boiler repair, the scheduler proposes a replacement and leaves the others alone. Teachers can note what each week depends on, such as a starter that must be fed in between. Learners who miss a session are sent the recipe by whatever means you normally use.

## Bookings and learners

Learners book a place and may note allergies, access needs and anything else the teacher should know. These notes are shown only to the coordinator and the teacher of that session. When a learner's allergy matches an allergen in the planned recipes, the booking is flagged for a conversation. It is not refused automatically, since a teacher can often offer a substitute.

```ts
const booking = kitchen.book("first-loaf-2027-01-19", {
  learner: "ref-204",
  allergies: ["sesame"],
});

console.log(booking.status, booking.flags);
```

A flag stays open until someone records what was agreed. The class sheet prints open flags at the top, where they cannot be missed. Delete health notes after the course ends unless the learner asks you to keep them. Old information of this kind is both sensitive and likely to be wrong.

It is worth agreeing a notice period for cancellations and stating it at the time of booking. Keep it forgiving, since people who fear a telling off tend to stay silent and simply not appear. A late message is still useful. It may let someone on the waiting list come, or at least stop the teacher from shopping for an extra station.

## Publishing the programme

People cannot book what they do not know about. The library can produce a plain list of upcoming classes with dates, lengths, places left and what to bring. Health notes and learner references are never included. Bounklirom dates each copy, so that a poster on the noticeboard can be checked against the current list. Print it in a large clear type and leave some at the food bank table, where plenty of interested people will not be looking online.

Booking should not require a computer or an email address. The coordinator can enter a booking taken at the desk or over the telephone in the same way as any other. A short reference is read back to the learner, who can quote it to change or cancel. Ask about allergies and access at that moment, using the same words each time. People answer more fully when the question is routine.

## Cancellations and waiting lists

People fall ill and buses fail to come. A cancelled place goes to the first person waiting, who has a set time to accept before it passes on. If the teacher cancels, every booked learner is listed with their preferred way of being told. The kitchen slot is released for other uses.

Some groups charge a small fee and others ask for a donation or nothing at all. The library records what you expect and what was waived, without showing other learners who paid. A quiet bursary place should stay quiet. Money itself is handled outside the software.

## Equipment and faults

Ovens drift, blenders lose their lids and one hob ring lights only when it feels like it. A fault can be raised against any item with a short description. An oven marked as out of use is removed from the count, and classes that then lack capacity are listed for you. Sharp knives and jam pans can be counted after each session. A missing item noticed the same day is usually in the wrong cupboard, and one noticed in a month is gone.

## Shopping and supplies

Each class can carry an ingredient list for one station. The library multiplies it by the number booked, subtracts what you say is already in the cupboard and produces a shopping list. It rounds up, because half an egg is not available. Perishable items are marked with the latest sensible day to buy them.

Stock figures drift unless somebody checks. A short count of the cupboard once a month keeps the list believable. Donated food can be noted with its date, and the list suggests classes that could use it soon. The teacher decides whether it is fit to use.

Think about what learners can realistically carry and afford at home. A class that depends on a mixer nobody owns may be enjoyable once and never repeated. Teachers can add a note on substitutes and simple equipment to each recipe. That note prints on the take home sheet. It costs a few minutes and makes the dish far more likely to appear on somebody's own table.

## The class sheet

On the day the teacher wants a single page. It gives the learners expected, the flags to discuss, the station layout, the shopping already done and the time by which the room must be clear. It can be printed or read from a phone. It is rebuilt from current data each time, so late bookings are included.

Compare the term with the one before only with care. A new bus timetable, a cold winter or a popular teacher moving away can change attendance more than anything the coordinator did. Add a line of context to the summary before sending it on. Numbers without that line invite conclusions they cannot support. A short remark from a learner, shared with permission, often tells a trustee more than a chart.

## Teachers and volunteers

Teaching in a shared kitchen includes a lot of work nobody sees. A session can list helpers for washing up, setting out and welcoming people at the door. The record shows who has done the clearing for several weeks running, which is a good prompt to share it around. Certificates are flagged a month before they lapse. A teacher with a lapsed one is not offered new slots until the date is updated, and existing sessions are listed for you to decide.

## Reviewing a term

At the end of a term the record shows which classes filled, which were cancelled and how the room was used through the week. Bounklirom can set this out in a plain summary for a funder or a trustee meeting, with no learner named. Empty Wednesday afternoons may be an opportunity or simply a time when nobody is free. Ask around before filling them.

## Food that is left over

Classes nearly always produce more than people can carry home. A session can note what was made, roughly how much was left and where it went. Chilled food has short safe limits, so follow your own hygiene rules and do not rely on memory about when something came out of the oven. Printed labels can show the dish, the time and the allergens from the confirmed list. Anything that cannot be labelled properly should not leave the kitchen with a stranger.

## What happens at the table

A schedule gets people into the room on the right day with the right flour. It cannot make a nervous cook feel welcome or persuade a table of strangers to eat together afterwards. Leave a little slack at the end of each class for that, and do not let the software book it away. Coordinators who protect the last twenty minutes often find that learners come back.
