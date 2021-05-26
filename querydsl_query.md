E1 and E2) or (E3 and E4) 같은 형태

List<Member> foundMembers = 
    queryFactory.selectFrom(member)
    .where((member.username.eq("joont").or(member.homeAddress.city.eq("seoul"))).and(member.username.eq("joont").or(member.homeAddress.city.eq("busan"))))
    .fetch();