# LSTtraining: Lizenz und Nutzungsbedingungen

**Version 1.0 | Stand: 12. Dezember 2026**  
Copyright (C) 2026 Frieder Knabe  
Hauptautor des Originalprojekts: Frieder Knabe  
Originalprojekt: https://github.com/Frief84/LSTtraining/

## 1. Zweck und Geltungsbereich

LSTtraining ist ein gemeinschaftsorientiertes Projekt zur Simulation der Leitstellenarbeit. Es soll insbesondere der privaten Nutzung, dem ehrenamtlichen Engagement, der nichtkommerziellen Aus- und Fortbildung sowie der gemeinschaftlichen Weiterentwicklung dienen.

Das Originalprojekt im Sinne dieser Lizenz ist das Repository https://github.com/Frief84/LSTtraining einschließlich seiner veröffentlichten Fassungen und der daraus urheberrechtlich abgeleiteten Werke. Für die einzelnen Bestandteile gelten die folgenden Lizenzzuordnungen. Alle neu unter LST-NC-1.0 veröffentlichten eigenen, unabhängig lizenzierbaren Bestandteile des Originalprojekts und ihre Bearbeitungen sollen dauerhaft unter dieser Lizenz stehen.

### 1.1 WordPress-Plugin: GPL-2.0-or-later

Die WordPress-Anbindung von LSTtraining wird unter der GNU General Public License, Version 2 oder (nach Wahl des Empfängers) einer späteren Version veröffentlicht. Dieser Lizenzbereich umfasst insbesondere:

- die Plugin-Hauptdatei `lsttraining-plugin.php`;
- die WordPress-spezifische Initialisierung, Aktivierung und Einbindung;
- WordPress-Hooks, Shortcodes, Benutzer- und Berechtigungsintegration sowie Administrationsanbindung;
- die WordPress-seitigen Adapter zur Kommunikation mit dem eigenständigen Simulationskern;
- alle weiteren Bestandteile, die aufgrund ihrer Herkunft oder ihrer Eigenschaft als abgeleitete Werke den GPL-Bedingungen unterliegen.

Die GPL gilt für diesen Bereich unverändert. Insbesondere wird die kommerzielle Nutzung der GPL-lizenzierten Bestandteile durch diese Lizenzdatei nicht eingeschränkt.

### 1.2 Eigenständige Simulationssoftware und eigene Inhalte: LST-NC-1.0

Für neu unter LST-NC-1.0 veröffentlichte, rechtlich und technisch eigenständige Bestandteile, an denen die erforderlichen Rechte bestehen, gilt ausschließlich die LSTtraining Noncommercial License 1.0. Dieser Lizenzbereich ist für sämtliche eigenständig lizenzierbaren fachlichen und funktionalen Bestandteile von LSTtraining vorgesehen, insbesondere:

- den eigenständigen Simulationskern und die Simulations-Engine;
- die Einsatzgenerierung, Einsatzabläufe, Anrufer- und Kommunikationslogik;
- die Simulation von Fahrzeugen, Status, Verfügbarkeit, Transport, Wetter, Zeit und Auslastung;
- eigenständige Simulationsoberflächen, Editoren, Fachlogik und Simulations-APIs;
- eigene Simulationsdaten, Einsatzvorlagen, Regelwerke, Datenmodelle, Datenbankstrukturen und Konfigurationen;
- eigene Grafiken, Dokumentation, Import- und Verarbeitungsskripte sowie weitere eigenständige projektbezogene Werke.

Die Zuordnung erfasst nur urheberrechtlich oder anderweitig schutzfähige eigene Werke und Rechte, die tatsächlich eingeräumt werden können. Sie begründet keine ausschließlichen Rechte an gemeinfreien Tatsachen, abstrakten Ideen, Methoden oder fremden Daten.

### 1.3 Abgrenzung und Kennzeichnung

Die Lizenzbereiche müssen technisch und rechtlich eigenständig sein. Als Zielstruktur sind ein GPL-lizenzierter WordPress-Adapter (z. B. `wordpress/`) und ein unabhängig ausführbarer Simulationskern (z. B. `core/`) mit klar definierter Schnittstelle vorgesehen. Die genannten Verzeichnisse sind eine Zielstruktur und keine Behauptung über den aktuellen Repository-Stand. Eigene Daten und Ressourcen können in separat gekennzeichneten Verzeichnissen bereitgestellt werden.

Die tatsächliche Zuordnung erfolgt durch eindeutige Lizenzhinweise in Dateien oder durch eindeutig abgegrenzte Verzeichnis-Lizenzdateien. Für die LST-NC-1.0 kann die Kennzeichnung `SPDX-License-Identifier: LicenseRef-LST-NC-1.0` und für die WordPress-Anbindung `SPDX-License-Identifier: GPL-2.0-or-later` verwendet werden.

Der derzeitige Quellcode in `includes/simulation/`, `includes/simulation-workspace.php`, `js/simulation-workspace.js` und den übrigen bisherigen Plugin-Dateien wird durch diese Beschreibung nicht automatisch umgewidmet. Insbesondere müssen vorhandene WordPress-Abhängigkeiten und bisherige GPL-Lizenzierungen vor einer neuen Zuordnung berücksichtigt werden. Bereits eingeräumte Rechte bleiben nach § 10 bestehen. Fremdlizenzen bleiben nach § 7 unberührt.

Die §§ 2 bis 9 gelten ausschließlich für die wirksam unter LST-NC-1.0 lizenzierten Bestandteile. Diese Bestimmungen sind keine Ergänzung oder Einschränkung der GPL. Bei einem GPL-pflichtigen Gesamtwerk dürfen die LST-NC-1.0-Bedingungen nicht als zusätzliche Einschränkungen der GPL auferlegt werden.

## 2. Einräumung nichtkommerzieller Nutzungsrechte (LST-NC-1.0)

Der jeweilige Rechteinhaber räumt jedermann ein unentgeltliches, weltweites, nicht ausschließliches Nutzungsrecht an den ausdrücklich unter LST-NC-1.0 lizenzierten Bestandteilen ein, soweit die folgenden Bedingungen eingehalten werden.

Gestattet sind insbesondere:

- private Nutzung und Betrieb zu Hobby- und Freizeitzwecken;
- nichtkommerzieller Betrieb eigener Simulationsinstanzen;
- nichtkommerzielle Aus- und Fortbildung, Forschung und Lehre;
- nichtkommerzielle Nutzung durch öffentliche Einrichtungen, Hilfsorganisationen, Feuerwehren, Rettungsdienste, Leitstellen, Vereine und gemeinnützige Organisationen;
- Einsichtnahme, Vervielfältigung, Bearbeitung und Weiterentwicklung des Quellcodes;
- unentgeltliche Weitergabe und Veröffentlichung unveränderter oder bearbeiteter Fassungen unter den Bedingungen dieser Lizenz.

Die Rechtsform oder Gemeinnützigkeit einer Organisation allein macht eine Nutzung nichtkommerziell. Öffentliche oder institutionelle Finanzierung und reguläre Personalkosten schließen eine nichtkommerzielle Nutzung für sich genommen nicht aus. Maßgeblich ist der konkrete Nutzungszweck nach § 3.

## 3. Ausschluss kommerzieller Nutzung durch Dritte

Jede direkte oder indirekte kommerzielle Nutzung der unter LST-NC-1.0 lizenzierten Bestandteile und darauf beruhender urheberrechtlich relevanter Bearbeitungen durch Dritte bedarf der vorherigen ausdrücklichen schriftlichen Genehmigung durch Frieder Knabe, soweit er zur Erteilung dieser Genehmigung berechtigt ist, und gegebenenfalls der Zustimmung weiterer Rechteinhaber. Ohne eine solche Zustimmung ist sie nicht gestattet.

Eine kommerzielle Nutzung liegt insbesondere vor, wenn die Nutzung auf Einnahmen, einen geschäftlichen Vorteil oder die Förderung einer entgeltlichen wirtschaftlichen Tätigkeit gerichtet ist. Eine Gewinnerzielungsabsicht ist hierfür nicht erforderlich.

Dies umfasst insbesondere:

- Verkauf, Vermietung, entgeltliche Lizenzierung oder kostenpflichtige Bereitstellung der Software;
- Betrieb entgeltlicher Simulationsplattformen, auch über Abonnements, Mitgliedschaften, Zugangscodes oder Einmalzahlungen;
- kostenpflichtige Zusatzfunktionen, Premium-Zugänge und In-App-Käufe;
- werbe- oder kommerziell sponsoringfinanzierte Simulationsangebote;
- entgeltliche Schulungen, Beratungen, Hosting-, Installations-, Wartungs- und Supportleistungen, soweit die lizenzierten Bestandteile hierfür genutzt werden;
- Einbindung in kommerzielle Produkte, Dienstleistungen und Plattformen;
- Nutzung als Bestandteil eines kostenlosen Angebots zur Förderung eines kommerziellen Geschäftsmodells;
- entgeltliche Verwertung von Bearbeitungen, Weiterentwicklungen oder Forks, soweit diese lizenzierte Bestandteile enthalten oder urheberrechtlich von ihnen abgeleitet sind.

Auch eine ausschließlich auf Kostendeckung gerichtete entgeltliche Bereitstellung der lizenzierten Bestandteile durch Dritte ist zustimmungspflichtig. Unentgeltliche Nutzung, die durch allgemeine öffentliche oder gemeinnützige Finanzierung ermöglicht wird, ist hingegen nicht allein deshalb kommerziell. Freiwillige Zuwendungen ohne Gegenleistung sind zulässig, sofern sie nicht Teil eines kommerziellen Geschäftsmodells sind.

Gesetzlich erlaubte Nutzungen, für die keine Zustimmung des Rechteinhabers erforderlich ist, bleiben unberührt.

## 4. Vorbehalt der eigenen kommerziellen Verwertung

Frieder Knabe behält sich als Hauptautor und Rechteinhaber, soweit ihm die hierfür erforderlichen Rechte zustehen, ausdrücklich sämtliche kommerziellen Verwertungsrechte vor. Die in § 3 geregelten Einschränkungen betreffen die Rechte, die Dritten mit dieser Lizenz eingeräumt werden, nicht die Ausübung eigener Rechte durch deren Inhaber.

Frieder Knabe ist insbesondere berechtigt,

- LSTtraining selbst kostenlos oder entgeltlich zu betreiben;
- Zugangsentgelte, Nutzungsgebühren und Abonnements einzuführen;
- kostenpflichtige Funktionen, Zusatzleistungen und Dienstleistungen anzubieten;
- freiwillige Spenden, Fördermittel und Sponsoring anzunehmen;
- Dritten gesonderte schriftliche Genehmigungen zur kommerziellen Nutzung zu erteilen, ohne die Lizenzbedingungen für die allgemeine Nutzung und Weitergabe zu ändern.

Einnahmen sollen insbesondere zur Deckung der laufenden Betriebs-, Server-, Hosting-, Infrastruktur-, Karten-, Wartungs- und Entwicklungskosten beitragen. Dies stellt keine ausschließliche Zweckbindung der Einnahmen und keine Beschränkung auf reine Kostendeckung dar.

Eine Verpflichtung, LSTtraining oder einzelne Dienste dauerhaft kostenfrei bereitzustellen, besteht nicht. Rechte Dritter und bestehende Lizenzpflichten bleiben unberührt.

## 5. Bearbeitung, Weitergabe und Urheberhinweise

Bei der Vervielfältigung, Bearbeitung oder Weitergabe unter LST-NC-1.0 gelten folgende Bedingungen:

- Bestehende Urheberrechts-, Autoren- und Lizenzhinweise sind vollständig zu erhalten.
- Eine Kopie dieser Lizenz und die einschlägigen Lizenzkennzeichnungen sind mitzugeben.
- Änderungen sind als solche zu kennzeichnen, einschließlich des Datums der Änderung.
- Bearbeitungen, Weiterentwicklungen und Forks dürfen, soweit sie urheberrechtlich von LST-NC-1.0-lizenzierten Bestandteilen abgeleitet sind, ausschließlich unter der unveränderten LSTtraining Noncommercial License 1.0 (LST-NC-1.0) weitergegeben oder veröffentlicht werden. Der vollständige entsprechende Quellcode der weitergegebenen oder veröffentlichten Fassung ist den Empfängern unter derselben Lizenz zugänglich zu machen.
- Eine Umlizenzierung, Unterlizenzierung unter abweichenden Bedingungen oder Änderung dieser Lizenz durch Lizenznehmer ist nicht gestattet. Eine gesonderte Genehmigung zur kommerziellen Nutzung hebt diese Pflicht nicht auf, soweit nicht zwingendes Recht entgegensteht.
- Bei jeder Weitergabe und Veröffentlichung ist Frieder Knabe als Hauptautor des Originalprojekts zu nennen und ein deutlich erkennbarer Verweis auf https://github.com/Frief84/LSTtraining aufzunehmen.
- Eine veränderte Fassung darf nicht irreführend als offizielle Version oder als vom Hauptautor unterstütztes Angebot ausgegeben werden.

Auch nicht öffentlich weitergegebene Bearbeitungen dürfen nur im Rahmen der eingeräumten nichtkommerziellen Nutzungsrechte verwendet werden. Beiträge zur Weiterentwicklung des Originalprojekts sind willkommen. Eine Verpflichtung, Änderungen an das ursprüngliche Repository zurückzugeben, besteht nicht.

## 6. Beiträge Dritter

Mitwirkende behalten die Urheberrechte an ihren eigenen Beiträgen. Beiträge zu LST-NC-1.0-lizenzierten Bestandteilen werden nur unter der unveränderten LST-NC-1.0 angenommen. Beiträge zu GPL-lizenzierten Bestandteilen unterliegen weiterhin den dafür geltenden GPL-Bedingungen. Die Zustimmung zur jeweiligen Lizenz muss vor Aufnahme des Beitrags vorliegen.

Die Einreichung eines Beitrags allein überträgt weder das Urheberrecht noch ausschließliche oder zusätzliche kommerzielle Nutzungsrechte auf Frieder Knabe. Soweit für den eigenen kommerziellen Betrieb weitergehende Rechte an Beiträgen erforderlich sind, sind diese gesondert mit dem jeweiligen Rechteinhaber zu vereinbaren.

## 7. Komponenten, Daten und Inhalte Dritter

Diese Lizenz ersetzt keine Lizenzbedingungen für eigenständig lizenzierte Komponenten, Bibliotheken, Karten, Geodaten, Grafiken, Fahrzeugdarstellungen oder sonstige Inhalte Dritter. Deren Urheberrechts- und Quellenhinweise sowie Lizenzbedingungen sind unabhängig zu beachten.

Insbesondere bleiben die Lizenzbedingungen von WordPress, OpenLayers, OpenStreetMap und gegebenenfalls weiteren eingebundenen Diensten, Datenquellen und Bibliotheken unberührt. Für diese Bestandteile werden durch LST-NC-1.0 keine zusätzlichen Rechte eingeräumt und keine Rechte aus deren eigenen Lizenzen eingeschränkt.

## 8. Gewährleistung und Haftung

Die Software wird im vorhandenen Entwicklungszustand bereitgestellt. Soweit gesetzlich zulässig, wird keine Gewähr für Fehlerfreiheit, Verfügbarkeit, Vollständigkeit oder Eignung für einen bestimmten Zweck übernommen.

LSTtraining ist ein Simulations- und Trainingssystem. Es ist nicht für die reale Alarmierung, Disposition oder Steuerung von Einsatzkräften oder als Ersatz für zertifizierte Einsatzleitsysteme bestimmt.

Die Haftung richtet sich nach den gesetzlichen Vorschriften. Soweit gesetzlich zulässig, ist die Haftung für einfach fahrlässig verursachte Schäden ausgeschlossen; dies gilt nicht bei Verletzung wesentlicher Vertragspflichten. In diesem Fall ist die Haftung bei einfacher Fahrlässigkeit auf den vorhersehbaren, vertragstypischen Schaden begrenzt, soweit gesetzlich zulässig.

Unberührt bleiben insbesondere die Haftung bei Vorsatz und grober Fahrlässigkeit, bei Verletzung von Leben, Körper oder Gesundheit, bei ausdrücklich übernommenen Garantien sowie jede sonstige zwingende gesetzliche Haftung.

## 9. Beendigung und gesetzliche Rechte

Bei einem Verstoß gegen die Bedingungen der LST-NC-1.0 enden die aufgrund dieser Lizenz eingeräumten Rechte des betreffenden Lizenznehmers automatisch, soweit gesetzlich zulässig. Rechte anderer Lizenznehmer, die die Lizenzbedingungen einhalten, bleiben unberührt. Eine erneute Einräumung kann durch den jeweiligen Rechteinhaber erfolgen.

Zwingende gesetzliche Rechte und Schranken des Urheberrechts werden durch diese Lizenz nicht eingeschränkt.

## 10. Bereits erteilte Lizenzen und Übergang

Bereits wirksam unter GPL-2.0-or-later oder anderen Lizenzen eingeräumte Nutzungsrechte bleiben unverändert bestehen. Diese Datei bewirkt keine rückwirkende Änderung oder Einschränkung solcher Rechte, auch nicht hinsichtlich kommerzieller Nutzung.

Eine zukünftige Lizenzierung eigenständiger Bestandteile unter LST-NC-1.0 setzt voraus, dass die erforderlichen Rechte vorliegen, keine entgegenstehenden Lizenzpflichten bestehen und die betroffenen Bestandteile ausdrücklich entsprechend gekennzeichnet werden. Die bisherige GPL-Kennzeichnung wird nicht pauschal durch LST-NC-1.0 ersetzt.

## 11. Kontakt und kommerzielle Lizenzanfragen

Anfragen zur kommerziellen Nutzung, zur Erteilung gesonderter Lizenzen und zu Kooperationen können an Frieder Knabe über das Originalprojekt gerichtet werden:

https://github.com/Frief84/LSTtraining/

Eine gesonderte kommerzielle Genehmigung gilt nur im ausdrücklich vereinbarten Umfang und gestattet für sich genommen keine Umlizenzierung veröffentlichter Weiterentwicklungen.

---

## Anhang: GNU General Public License, Version 2

Für die unter GPL-2.0-or-later lizenzierten Bestandteile gelten die Bedingungen der GNU General Public License, Version 2 oder nach Wahl des Empfängers einer späteren Version. Der nachstehende englische Lizenztext ist für die GPL-lizenzierten Bestandteile maßgeblich.

```text
                    GNU GENERAL PUBLIC LICENSE
                       Version 2, June 1991

 Copyright (C) 1989, 1991 Free Software Foundation, Inc.,
 <https://fsf.org/>
 Everyone is permitted to copy and distribute verbatim copies
 of this license document, but changing it is not allowed.

                            Preamble

  The licenses for most software are designed to take away your
freedom to share and change it.  By contrast, the GNU General Public
License is intended to guarantee your freedom to share and change free
software--to make sure the software is free for all its users.  This
General Public License applies to most of the Free Software
Foundation's software and to any other program whose authors commit to
using it.  (Some other Free Software Foundation software is covered by
the GNU Lesser General Public License instead.)  You can apply it to
your programs, too.

  When we speak of free software, we are referring to freedom, not
price.  Our General Public Licenses are designed to make sure that you
have the freedom to distribute copies of free software (and charge for
this service if you wish), that you receive source code or can get it
if you want it, that you can change the software or use pieces of it
in new free programs; and that you know you can do these things.

  To protect your rights, we need to make restrictions that forbid
anyone to deny you these rights or to ask you to surrender the rights.
These restrictions translate to certain responsibilities for you if you
distribute copies of the software, or if you modify it.

  For example, if you distribute copies of such a program, whether
gratis or for a fee, you must give the recipients all the rights that
you have.  You must make sure that they, too, receive or can get the
source code.  And you must show them these terms so they know their
rights.

  We protect your rights with two steps: (1) copyright the software, and
(2) offer you this license which gives you legal permission to copy,
distribute and/or modify the software.

  Also, for each author's protection and ours, we want to make certain
that everyone understands that there is no warranty for this free
software.  If the software is modified by someone else and passed on, we
want its recipients to know that what they have is not the original, so
that any problems introduced by others will not reflect on the original
authors' reputations.

  Finally, any free program is threatened constantly by software
patents.  We wish to avoid the danger that redistributors of a free
program will individually obtain patent licenses, in effect making the
program proprietary.  To prevent this, we have made it clear that any
patent must be licensed for everyone's free use or not licensed at all.

  The precise terms and conditions for copying, distribution and
modification follow.

                    GNU GENERAL PUBLIC LICENSE
   TERMS AND CONDITIONS FOR COPYING, DISTRIBUTION AND MODIFICATION

  0. This License applies to any program or other work which contains
a notice placed by the copyright holder saying it may be distributed
under the terms of this General Public License.  The "Program", below,
refers to any such program or work, and a "work based on the Program"
means either the Program or any derivative work under copyright law:
that is to say, a work containing the Program or a portion of it,
either verbatim or with modifications and/or translated into another
language.  (Hereinafter, translation is included without limitation in
the term "modification".)  Each licensee is addressed as "you".

Activities other than copying, distribution and modification are not
covered by this License; they are outside its scope.  The act of
running the Program is not restricted, and the output from the Program
is covered only if its contents constitute a work based on the
Program (independent of having been made by running the Program).
Whether that is true depends on what the Program does.

  1. You may copy and distribute verbatim copies of the Program's
source code as you receive it, in any medium, provided that you
conspicuously and appropriately publish on each copy an appropriate
copyright notice and disclaimer of warranty; keep intact all the
notices that refer to this License and to the absence of any warranty;
and give any other recipients of the Program a copy of this License
along with the Program.

You may charge a fee for the physical act of transferring a copy, and
you may at your option offer warranty protection in exchange for a fee.

  2. You may modify your copy or copies of the Program or any portion
of it, thus forming a work based on the Program, and copy and
distribute such modifications or work under the terms of Section 1
above, provided that you also meet all of these conditions:

    a) You must cause the modified files to carry prominent notices
    stating that you changed the files and the date of any change.

    b) You must cause any work that you distribute or publish, that in
    whole or in part contains or is derived from the Program or any
    part thereof, to be licensed as a whole at no charge to all third
    parties under the terms of this License.

    c) If the modified program normally reads commands interactively
    when run, you must cause it, when started running for such
    interactive use in the most ordinary way, to print or display an
    announcement including an appropriate copyright notice and a
    notice that there is no warranty (or else, saying that you provide
    a warranty) and that users may redistribute the program under
    these conditions, and telling the user how to view a copy of this
    License.  (Exception: if the Program itself is interactive but
    does not normally print such an announcement, your work based on
    the Program is not required to print an announcement.)

These requirements apply to the modified work as a whole.  If
identifiable sections of that work are not derived from the Program,
and can be reasonably considered independent and separate works in
themselves, then this License, and its terms, do not apply to those
sections when you distribute them as separate works.  But when you
distribute the same sections as part of a whole which is a work based
on the Program, the distribution of the whole must be on the terms of
this License, whose permissions for other licensees extend to the
entire whole, and thus to each and every part regardless of who wrote it.

Thus, it is not the intent of this section to claim rights or contest
your rights to work written entirely by you; rather, the intent is to
exercise the right to control the distribution of derivative or
collective works based on the Program.

In addition, mere aggregation of another work not based on the Program
with the Program (or with a work based on the Program) on a volume of
a storage or distribution medium does not bring the other work under
the scope of this License.

  3. You may copy and distribute the Program (or a work based on it,
under Section 2) in object code or executable form under the terms of
Sections 1 and 2 above provided that you also do one of the following:

    a) Accompany it with the complete corresponding machine-readable
    source code, which must be distributed under the terms of Sections
    1 and 2 above on a medium customarily used for software interchange; or,

    b) Accompany it with a written offer, valid for at least three
    years, to give any third party, for a charge no more than your
    cost of physically performing source distribution, a complete
    machine-readable copy of the corresponding source code, to be
    distributed under the terms of Sections 1 and 2 above on a medium
    customarily used for software interchange; or,

    c) Accompany it with the information you received as to the offer
    to distribute corresponding source code.  (This alternative is
    allowed only for noncommercial distribution and only if you
    received the program in object code or executable form with such
    an offer, in accord with Subsection b above.)

The source code for a work means the preferred form of the work for
making modifications to it.  For an executable work, complete source
code means all the source code for all modules it contains, plus any
associated interface definition files, plus the scripts used to
control compilation and installation of the executable.  However, as a
special exception, the source code distributed need not include
anything that is normally distributed (in either source or binary
form) with the major components (compiler, kernel, and so on) of the
operating system on which the executable runs, unless that component
itself accompanies the executable.

If distribution of executable or object code is made by offering
access to copy from a designated place, then offering equivalent
access to copy the source code from the same place counts as
distribution of the source code, even though third parties are not
compelled to copy the source along with the object code.

  4. You may not copy, modify, sublicense, or distribute the Program
except as expressly provided under this License.  Any attempt
otherwise to copy, modify, sublicense or distribute the Program is
void, and will automatically terminate your rights under this License.
However, parties who have received copies, or rights, from you under
this License will not have their licenses terminated so long as such
parties remain in full compliance.

  5. You are not required to accept this License, since you have not
signed it.  However, nothing else grants you permission to modify or
distribute the Program or its derivative works.  These actions are
prohibited by law if you do not accept this License.  Therefore, by
modifying or distributing the Program (or any work based on the
Program), you indicate your acceptance of this License to do so, and
all its terms and conditions for copying, distributing or modifying
the Program or works based on it.

  6. Each time you redistribute the Program (or any work based on the
Program), the recipient automatically receives a license from the
original licensor to copy, distribute or modify the Program subject to
these terms and conditions.  You may not impose any further
restrictions on the recipients' exercise of the rights granted herein.
You are not responsible for enforcing compliance by third parties to
this License.

  7. If, as a consequence of a court judgment or allegation of patent
infringement or for any other reason (not limited to patent issues),
conditions are imposed on you (whether by court order, agreement or
otherwise) that contradict the conditions of this License, they do not
excuse you from the conditions of this License.  If you cannot
distribute so as to satisfy simultaneously your obligations under this
License and any other pertinent obligations, then as a consequence you
may not distribute the Program at all.  For example, if a patent
license would not permit royalty-free redistribution of the Program by
all those who receive copies directly or indirectly through you, then
the only way you could satisfy both it and this License would be to
refrain entirely from distribution of the Program.

If any portion of this section is held invalid or unenforceable under
any particular circumstance, the balance of the section is intended to
apply and the section as a whole is intended to apply in other
circumstances.

It is not the purpose of this section to induce you to infringe any
patents or other property right claims or to contest validity of any
such claims; this section has the sole purpose of protecting the
integrity of the free software distribution system, which is
implemented by public license practices.  Many people have made
generous contributions to the wide range of software distributed
through that system in reliance on consistent application of that
system; it is up to the author/donor to decide if he or she is willing
to distribute software through any other system and a licensee cannot
impose that choice.

This section is intended to make thoroughly clear what is believed to
be a consequence of the rest of this License.

  8. If the distribution and/or use of the Program is restricted in
certain countries either by patents or by copyrighted interfaces, the
original copyright holder who places the Program under this License
may add an explicit geographical distribution limitation excluding
those countries, so that distribution is permitted only in or among
countries not thus excluded.  In such case, this License incorporates
the limitation as if written in the body of this License.

  9. The Free Software Foundation may publish revised and/or new versions
of the General Public License from time to time.  Such new versions will
be similar in spirit to the present version, but may differ in detail to
address new problems or concerns.

Each version is given a distinguishing version number.  If the Program
specifies a version number of this License which applies to it and "any
later version", you have the option of following the terms and conditions
either of that version or of any later version published by the Free
Software Foundation.  If the Program does not specify a version number of
this License, you may choose any version ever published by the Free Software
Foundation.

  10. If you wish to incorporate parts of the Program into other free
programs whose distribution conditions are different, write to the author
to ask for permission.  For software which is copyrighted by the Free
Software Foundation, write to the Free Software Foundation; we sometimes
make exceptions for this.  Our decision will be guided by the two goals
of preserving the free status of all derivatives of our free software and
of promoting the sharing and reuse of software generally.

                            NO WARRANTY

  11. BECAUSE THE PROGRAM IS LICENSED FREE OF CHARGE, THERE IS NO WARRANTY
FOR THE PROGRAM, TO THE EXTENT PERMITTED BY APPLICABLE LAW.  EXCEPT WHEN
OTHERWISE STATED IN WRITING THE COPYRIGHT HOLDERS AND/OR OTHER PARTIES
PROVIDE THE PROGRAM "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED
OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE.  THE ENTIRE RISK AS
TO THE QUALITY AND PERFORMANCE OF THE PROGRAM IS WITH YOU.  SHOULD THE
PROGRAM PROVE DEFECTIVE, YOU ASSUME THE COST OF ALL NECESSARY SERVICING,
REPAIR OR CORRECTION.

  12. IN NO EVENT UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING
WILL ANY COPYRIGHT HOLDER, OR ANY OTHER PARTY WHO MAY MODIFY AND/OR
REDISTRIBUTE THE PROGRAM AS PERMITTED ABOVE, BE LIABLE TO YOU FOR DAMAGES,
INCLUDING ANY GENERAL, SPECIAL, INCIDENTAL OR CONSEQUENTIAL DAMAGES ARISING
OUT OF THE USE OR INABILITY TO USE THE PROGRAM (INCLUDING BUT NOT LIMITED
TO LOSS OF DATA OR DATA BEING RENDERED INACCURATE OR LOSSES SUSTAINED BY
YOU OR THIRD PARTIES OR A FAILURE OF THE PROGRAM TO OPERATE WITH ANY OTHER
PROGRAMS), EVEN IF SUCH HOLDER OR OTHER PARTY HAS BEEN ADVISED OF THE
POSSIBILITY OF SUCH DAMAGES.

                     END OF TERMS AND CONDITIONS

            How to Apply These Terms to Your New Programs

  If you develop a new program, and you want it to be of the greatest
possible use to the public, the best way to achieve this is to make it
free software which everyone can redistribute and change under these terms.

  To do so, attach the following notices to the program.  It is safest
to attach them to the start of each source file to most effectively
convey the exclusion of warranty; and each file should have at least
the "copyright" line and a pointer to where the full notice is found.

    <one line to give the program's name and a brief idea of what it does.>
    Copyright (C) <year>  <name of author>

    This program is free software; you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation; either version 2 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License along
    with this program; if not, see <https://www.gnu.org/licenses/>.

Also add information on how to contact you by electronic and paper mail.

If the program is interactive, make it output a short notice like this
when it starts in an interactive mode:

    Gnomovision version 69, Copyright (C) year name of author
    Gnomovision comes with ABSOLUTELY NO WARRANTY; for details type `show w'.
    This is free software, and you are welcome to redistribute it
    under certain conditions; type `show c' for details.

The hypothetical commands `show w' and `show c' should show the appropriate
parts of the General Public License.  Of course, the commands you use may
be called something other than `show w' and `show c'; they could even be
mouse-clicks or menu items--whatever suits your program.

You should also get your employer (if you work as a programmer) or your
school, if any, to sign a "copyright disclaimer" for the program, if
necessary.  Here is a sample; alter the names:

  Yoyodyne, Inc., hereby disclaims all copyright interest in the program
  `Gnomovision' (which makes passes at compilers) written by James Hacker.

  <signature of Moe Ghoul>, 1 April 1989
  Moe Ghoul, President of Vice

This General Public License does not permit incorporating your program into
proprietary programs.  If your program is a subroutine library, you may
consider it more useful to permit linking proprietary applications with the
library.  If this is what you want to do, use the GNU Lesser General
Public License instead of this License.

```
