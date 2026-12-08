+++
title = "Home"
description = """\
  The Church of Christ, Scientist, commemorates the words and \
  works of Christ Jesus. Christian Science teaches that God is Love and that we \
  are His beloved children. Understanding God's nature and His power leads to \
  healing in individual lives, as well as in the community and the world.\
  """
template = "page.html"

[extra]
keywords = [
  "Christian Science",
  "healing",
]
+++

<aside class="announcement-banner" style="padding-top: 7pt; padding-bottom: 7pt">
  <strong>Bible Study: NEW DATE!! Thursday, December 10th </strong>
  <br> Thursday at 1 pm in the Reading Room.<br>
  We'll discuss chapter 14 from the gospel of Mark.<br>
</aside>

<aside class="announcement-banner-blue" style="padding-top: 7pt; padding-bottom: 7pt">
  <strong>Local Christian Science Event</strong> <br>  
  "Is Jesus' Healing Work a Model for Today?" <br>
  by Alexandre Fischer of Gan, France on January 31, 2027 <br>
  at 4 pm in Cocoa, FL. <br>
  <!-- Click this link for more info: <br> -->

{% button(url="https://cschurchcocoatoday.com/healing-lecture/") %}
Click for Event Info: Is Jesus' Healing Work A Model for Today?
{% end %}
</aside>




<div class="content-and-sidebar">

<section>

# Welcome!

The *Church of Christ, Scientist,* commemorates the words and
works of Christ Jesus. Christian Science teaches that God is Love and that we
are His beloved children. Understanding God's nature and His power leads to
healing in individual lives, as well as in the community and the world.

You are welcome to join our [Sunday and Wednesday services](@/services-and-sunday-school.md).
Children and teenagers (under age 20) are welcome to attend [Sunday School](@/services-and-sunday-school.md).

# What is Christian Science?

Mary Baker Eddy, who discovered and founded Christian Science, defined it as
"the law of God, the law of good..." ([Rudimental Divine
Science](https://mbeinstitute.org/Prose_Works/Rudimental_Divine_Science.html),
p. 1). In Christian Science, God is understood to be infinite Love, and so
invariably good that a clear glimpse of this through prayer has power to heal,
redeem, and restore anyone.

A lifelong student of the Bible, who yearned from her youth to find deeper
answers to the persistent question of human suffering, Mary Baker Eddy turned
wholeheartedly to God when she experienced a critical injury in 1866. As she
read accounts of Jesus’ swift, powerful healings, a new sense of God, Spirit, as
the true reality flooded her thought and healed her. Impelled to understand the
Principle behind this experience, she continued to search for and find in the
Bible the underlying laws of God that would form the basis of her teaching and
practice of Christian Science.

From her time to ours, many have found that when they understand their
relationship to God better through this Science of Christianity, their health is
restored and character transformed. And each healing inspires a heartfelt desire
to help others know and experience how loved we all are by God.

{% button(url="https://www.christianscience.com/what-is-christian-science") %}
Learn more about Christian Science
{% end %}

# Reading Room

Our Reading Room is for the community. It provides a quiet place to pray, study, and explore the Bible,
the writings of Mary Baker Eddy, and Christian Science publications.

{% button(local="@/reading-room.md") %}
Learn more about our Reading Room
{% end %}

</section>

<aside class="right">

{{ visit() }}

</aside>

</div>
